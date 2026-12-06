---
title: "【Next.js 16.5】'use cache: remote' のキャッシュがデプロイ後も再利用される条件を検証した"
tags:
  - Next.js
  - React
  - Redis
  - cache
  - TypeScript
private: false
updated_at: ''
id: null
organization_url_name: null
slide: false
ignorePublish: true
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

`'use cache: remote'` を Redis などでセルフホスト運用している人、検討している人に向けた記事です。

Next.js 16.5 から、Redis などの外部ストアに保存した `'use cache: remote'` のキャッシュは、Turbopack でビルドしていればデプロイ後も使われるようになりました（公式ブログでは Cross-deployment caching、この記事ではクロスデプロイキャッシュと呼びます）。ただし、試すと再利用されない場面がいくつもありました。セルフホスト環境で確かめた結果と、そこから分かる注意点は次の4つです。

- 再利用するかは**ファイル単位**で決まる。同じファイルにある別の関数の import 先や環境変数を変えただけでも、そのファイルの関数がすべて作り直しになる
- 同じファイルかその import 先に `process.env[name]` が1か所あると、そのファイルの関数はすべてデプロイごとに作り直しになる
- `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` を固定しないと、`.next/cache` を残さない CI や Docker のビルドでは毎回作り直しになる
- デプロイでキャッシュが消えなくなるので、データをすぐ反映したいときは `updateTag` などで明示的に無効にする

検証に使ったコードは次のリポジトリにあります。

https://github.com/yamazaki-yuki-23/nextjs-cross-deploy-cache-playground

## `'use cache: remote'` とは

Next.js 16 では、`cacheComponents: true` を設定すると、関数の先頭に `'use cache'` と書くだけで戻り値をキャッシュできます。`'use cache'` は標準ではサーバーのメモリに保存します。

キャッシュの読み書きは、キャッシュハンドラと呼ぶモジュールが行います。既定のハンドラはメモリに保存します。`'use cache: remote'` は、`remote` という名前のキャッシュハンドラに保存する指定です。ハンドラを登録して保存先を Redis などの外部ストアにすると、全サーバーでキャッシュを共有できます。登録しなければ `'use cache'` と同じくメモリに保存され、デプロイ後の再利用も起きません。

![左は 'use cache' で、サーバー1とサーバー2がそれぞれメモリにキャッシュを持ち、再起動やデプロイで消える。右は 'use cache: remote' で、2台のサーバーが Redis などの外部ストアを共有する](https://raw.githubusercontent.com/yamazaki-yuki-23/qiita-tech-blogs/main/assets/2026-12-nextjs-cross-deployment-cache/remote.png)

セルフホストでは、ハンドラを自作するかコミュニティ製のものを用意し、`next.config.ts` に登録します。

```ts:next.config.ts
import type { NextConfig } from "next";
import path from "node:path";

const nextConfig: NextConfig = {
  cacheComponents: true,
  cacheHandlers: {
    remote: path.resolve("./cache-handlers/redis-handler.ts"),
  },
};

export default nextConfig;
```

`next start` はハンドラのファイルをビルドせずに読み込みます。そのため、ハンドラを `.ts` で書く場合は、型除去が既定で有効な Node.js 22.18 以降が必要です（公式ドキュメントの例は `.js` です）。型除去では `enum` など変換が必要な構文は使えません。また、型だけの import は `import type` で書きます。

[公式ドキュメント](https://nextjs.org/docs/app/api-reference/directives/use-cache-remote)では、レート制限のある API や遅いデータベースへの問い合わせを減らす用途が挙げられています。

## 16.5 で変わったこと

16.4 までは、キャッシュのキーにビルド ID が入っていました。ビルド ID はビルドのたびに変わるので、関数を変えていなくてもデプロイ直後は前のキャッシュが見つかりません。

[16.5](https://nextjs.org/blog/next-16-5#cross-deployment-caching) では、ビルド ID の代わりに「関数を置いたファイルと、そこから import しているすべてのファイル（import 先の import 先も含む）のコードのハッシュ」と「そこで読む環境変数の値のハッシュ」がキーに入ります。コードと環境変数が同じなら、次のデプロイでも同じキーになります。

![16.4 までは2回目のデプロイでビルド ID が変わり、キャッシュが見つからない。16.5 からはコードのハッシュと環境変数の値が同じなので、キャッシュが見つかる](https://raw.githubusercontent.com/yamazaki-yuki-23/qiita-tech-blogs/main/assets/2026-12-nextjs-cross-deployment-cache/deploy-key.gif)

キーにはコードのハッシュと一緒に Next.js のバージョンも入るので、Next.js を更新したデプロイでは一度すべて作り直しになります。

また、[公式ドキュメント](https://nextjs.org/docs/app/api-reference/directives/use-cache#cache-keys)によると、`next build --webpack` でビルドした場合は 16.4 までと同じくビルド ID がキーに入ります。`next dev` で動かす場合と、後述の `process.env[name]` を使う場合も同じです。ビルド ID がキーに入るときは、`next.config` で `deploymentId` を設定していればその値が代わりに使われます（この記事では未検証）。

## 検証の方法

検証はすべて Next.js 16 の既定の Turbopack でビルドしました。

| 項目 | バージョン |
|---|---|
| Next.js | 16.5.0（Turbopack） |
| Node.js | 26.12.0 |
| Redis | 8.6.1 |

`next build` から `next start` までを1回のデプロイとし、Redis は動かしたままデプロイを繰り返しました。キャッシュハンドラは Redis に保存するだけの最小限のもので、TypeScript で書いています。Node.js の型除去でそのまま読み込んでいます。

キャッシュする関数は5つ用意しました。どれも1秒待ってから、実行した時刻を返します。

| 関数 | ファイル | 内容 |
|---|---|---|
| A | `lib/data.ts` | `lib/format.ts` を import する |
| B | `lib/data.ts` | 環境変数 `GREETING` を読む |
| C | `lib/dynamic-env.ts` | `process.env[name]` で環境変数を読む（`getDynamicEnv("GREETING")` として呼ぶ） |
| D | `lib/split/report.ts` | A と同じ処理を別ファイルに置いたもの |
| E | `lib/split/greeting.ts` | B と同じ処理を別ファイルに置いたもの |

```ts:lib/data.ts
import { cacheLife } from "next/cache";
import { formatTime } from "./format";

const sleep = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms));

export async function getReport() {
  "use cache: remote";
  cacheLife("days");
  await sleep(1000); // 遅い API 呼び出しの代わり
  return { generatedAt: formatTime(new Date()) };
}

export async function getGreeting() {
  "use cache: remote";
  cacheLife("days");
  await sleep(1000);
  return { greeting: process.env.GREETING ?? "(unset)", generatedAt: new Date().toISOString() };
}
```

`scenario.sh` では次の順にデプロイします。変更は元に戻さず、次の手順に引き継ぎます。

1. 初回デプロイ（`GREETING=hello`）
2. キャッシュする関数と無関係な `app/about/page.tsx` だけを変更
3. `lib/format.ts`（A と D が import）だけを変更
4. コードはそのままで `GREETING=bye` にする
5. `GREETING=hello` に戻す
6. ビルドせず、`GREETING=bye` で `next start` だけをやり直す

手元で試すときは、Node.js 22.18 以降、Docker、`curl`、`openssl` を用意して次を実行します。`scenario.sh` と `encryption-key.sh` は最初に Redis の全データを消します。どのスクリプトも、途中で変えたファイルを最後に `git checkout` で戻します。

```bash
git clone https://github.com/yamazaki-yuki-23/nextjs-cross-deploy-cache-playground
cd nextjs-cross-deploy-cache-playground
npm install
docker compose up -d                # Redis を起動（127.0.0.1:6379）
./scripts/scenario.sh               # 手順1〜6
./scripts/encryption-key.sh         # 暗号化キーの検証
./scripts/same-file-dynamic-env.sh  # 同じファイルで環境変数を動的に読む場合
```

## 結果

手順2〜6の結果は次のとおりです。「再利用」は前のどれかのデプロイで作ったキャッシュを使ったことを表します。判定には2つの情報を使いました。1つはトップページに表示した各関数の時刻で、それより前のいずれかのデプロイと同じ時刻なら再利用です。もう1つはハンドラのログの `HIT` / `MISS` です。

![手順2〜6の結果の表。無関係なページの変更ではC以外が再利用。lib/format.ts の変更では E 以外が作り直しで、B は巻き込まれた。GREETING=bye では D 以外が作り直しで、A は巻き込まれた。hello に戻すと C 以外が再利用。ビルドせず bye で再起動するとすべて再利用されたが、C の値は hello のままだった](https://raw.githubusercontent.com/yamazaki-yuki-23/qiita-tech-blogs/main/assets/2026-12-nextjs-cross-deployment-cache/matrix.png)

手順2では、ビルド ID が変わっても A、B、D、E は手順1のキャッシュを使いました。これが 16.5 で加わった動作です。C だけは `process.env[name]` で環境変数を読むため、16.4 までと同じくビルドごとに作り直しになりました（理由は後述）。

### 同じファイルの関数は一緒に作り直しになる

予想と違ったのは、手順3（`lib/format.ts` を変更）と手順4（`GREETING=bye`）です。B は `lib/format.ts` を使っていないのに、手順3で作り直しになりました。A は `GREETING` を読んでいないのに、手順4で作り直しになりました。どちらも変更の影響を受ける関数と同じファイルにあったためです。

![lib/data.ts の A と B は、format.ts の変更でも GREETING の変更でも一緒に作り直しになる。別ファイルの D と E は、関係する変更のときだけ作り直しになる。lib/data.ts に process.env[name] を足すと、A と B もビルド ID のキーに戻る](https://raw.githubusercontent.com/yamazaki-yuki-23/qiita-tech-blogs/main/assets/2026-12-nextjs-cross-deployment-cache/file-unit.gif)

図の最後のコマ（`process.env[name]` を足した場合）は、次の節で説明します。

ビルド結果の `.next/server/server-reference-manifest.json` を見ると理由が分かります。関数ごとの `durability` という記録に、キーに使うコードのハッシュと環境変数の名前が入っていて、A と B は同じ値でした。このファイルは Next.js の内部ファイルで、形式は 16.5.0 で確認したものです。

<details><summary>manifest の確認方法と出力</summary>

```bash
npx next build
node -e 'const m=require("./.next/server/server-reference-manifest.json");for(const v of Object.values(m.node))console.log(v.filename,JSON.stringify(v.durability))'
```

実際の出力は入れ子の JSON です。形を整え、`runtimeEnvVarsExistence` と、Next.js 自身が読む環境変数（`NEXT_` などで始まるもの）を省くと次のようになります。

```text
lib/data.ts           codeHash: 826cba8c…  runtimeEnvVarsRead: ["GREETING"]   ← A
lib/data.ts           codeHash: 826cba8c…  runtimeEnvVarsRead: ["GREETING"]   ← B
lib/dynamic-env.ts    （記録なし）                                           ← C
lib/split/report.ts   codeHash: ff0f3696…  runtimeEnvVarsRead: []             ← D
lib/split/greeting.ts codeHash: 21a9e54d…  runtimeEnvVarsRead: ["GREETING"]   ← E
```

`codeHash` は暗号化キーによっても変わるので、手元で実行すると値は一致しません。また、このファイルには Server Actions の暗号化キー（`encryptionKey`）も入っているので、そのまま共有しないでください。

</details>

### `process.env[name]` が1か所あるとファイル全体が対象外になる

私が最初に書いた検証コードでは、C を A、B と同じ `lib/data.ts` に置いていました。無関係なページだけを変えてデプロイすると、A と B まで作り直しになりました。

最初はクロスデプロイキャッシュが動いていないのだと思いました。manifest を開くと、`lib/data.ts` の3つの関数すべてで `durability` がありません。C の `process.env[name]` があるだけで、A と B も 16.4 までと同じビルド ID のキーに戻っていました。`scripts/same-file-dynamic-env.sh` を実行すると、`lib/data.ts` の関数から `durability` が消えることを manifest で確認できます。

このスクリプトが確かめるのは manifest の変化までで、A と B が作り直しになったのは最初の検証コードでデプロイしたときの結果です。

[公式ドキュメント](https://nextjs.org/docs/app/api-reference/directives/use-cache-remote#when-entries-are-not-reused)にも、関数のファイルかその import 先で環境変数を動的に読むと再利用されないとあります。`loadSettings(process.env)` のように `process.env` を丸ごと渡す書き方も同じ扱いです。ただ、判定がファイル単位なので、`process.env[name]` を使わない同じファイルの関数まで巻き込まれることには、動かすまで気付きませんでした。C を `lib/dynamic-env.ts` に移すと、A と B は再利用されるようになりました。

### 環境変数の値は起動時のものが使われる

手順6では、ビルドし直さずに `GREETING=bye` で `next start` をやり直しました。A、B、E は手順4（`bye` のとき）のキャッシュに切り替わりました。キーにはビルド時ではなく実行時の値が入っています。

一方、C は手順5のキャッシュを使い、`bye` のはずが `hello` を返しました。C のキーにはビルド ID が入っていて、環境変数の値は入らないためです。`cacheLife("days")` では、1日（`revalidate`）を過ぎて裏側で作り直されるまで古い値を返します。

## 暗号化キーを固定しないと作り直しになる

manifest の環境変数の一覧には、Next.js 自身が読む `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` も入っていました。Server Actions の暗号化キーです（[以前の記事](https://qiita.com/tamakiiii/items/1e8c03049c8d6c117858)で扱いました）。無関係なページだけを変えながら、キーの渡し方を変えてデプロイしました。

| 暗号化キー | A、B、D、E |
|---|---|
| 前回と同じ値を同じ渡し方で渡す | 再利用 |
| 前回と違う値を渡す | 作り直し |
| 同じ値のまま、渡す先を `next build` だけから `next build` と `next start` の両方に変える | 作り直し |
| 設定せず、`.next` を消してからビルド（`.next/cache` を残さない CI や Docker と同じ状態） | 作り直し |
| 以前と同じ固定値を `next build` に渡し、`.next` を消してからビルド | 再利用（その値で作ったキャッシュ） |

暗号化キーは、2か所でキャッシュのキーに影響します。1つはコードのハッシュ（`codeHash`）です。`next build` に渡すキーの値だけを変えると、manifest の `codeHash` が変わり、キャッシュも作り直しになりました。もう1つは、manifest の `runtimeEnvVarsRead` に入っている `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` です。値が同じでも渡し方を変えると作り直しになったのは、こちらが原因です。[16.5.0 のソースコード](https://github.com/vercel/next.js/blob/v16.5.0/packages/next/src/server/use-cache/use-cache-wrapper.ts)によると、`next start` の時点で環境変数が未設定なら名前だけを、設定済みなら名前と値を、ハッシュにしてキーに入れます。

キーを設定しない場合、Next.js は自動で作ったキーを `.next/cache/.rscinfo` に保存し、14日間は次のビルドでも使い回します（[16.5.0 のソースコード](https://github.com/vercel/next.js/blob/v16.5.0/packages/next/src/server/app-render/encryption-utils-server.ts)）。同じディレクトリでビルドを繰り返す手元では再利用されても、`.next/cache` を残さないビルドでは毎回作り直しになります。`.next/cache` を残すビルドでも、ソースコード上は14日を過ぎるとキーが作り直されるので、そのデプロイで作り直しになるはずです（14日後の動作は未検証）。

暗号化キーはシークレットとして保存し、毎回同じ値を同じ渡し方で渡します。[公式ドキュメント](https://nextjs.org/docs/app/guides/self-hosting#server-functions-encryption-key)は、`next build` に渡せばビルド結果に埋め込まれて実行時に使われると説明しているので、`next build` にだけ渡す形にそろえるのが分かりやすいです。この場合はキーがビルド結果に埋め込まれるので、`.next` や Docker イメージもシークレットと同じ範囲で管理します。キーをローテーションしたデプロイでは、キャッシュも作り直しになります。

## 実務で確認すること

- **キャッシュする関数はファイルを分ける。** import 先や読む環境変数が違う関数を同じファイルに置かない
- **環境変数は `process.env.API_URL` のように名前で読む。** `process.env[key]` や `process.env` を丸ごと渡す書き方を、キャッシュする関数のファイルとその import 先に置かない
- **`NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` を固定する。** 値と渡し方をデプロイごとに変えない
- **デプロイでキャッシュが消える前提をやめる。** データをすぐ反映したいときは、`cacheTag` でタグを付け、Server Action では `updateTag`、Route Handler では `revalidateTag(tag, { expire: 0 })` を呼ぶ（ハンドラがタグに対応している場合。この一覧の最後の項目を参照）。`revalidateTag(tag, "max")` は古い値を返しながら裏側で作り直すので、すぐには反映されない
- **キーに入らない変更では、キャッシュは作り直されない。** DB のスキーマや外部 API の応答形式を変えても、関数のファイルと import 先のコード、読む環境変数、Next.js のバージョンが同じならキーは変わらず、古い形式の値が返る。こうしたデプロイでは、対象のタグを無効にする
- **自作のハンドラでは、タグと削除を自分で実装する。** 今回の検証用ハンドラは `expire` を Redis の TTL にしているが、タグには対応していない。Next.js はストアからエントリを消さず、コードを変えたデプロイで使われなくなった古いキーも残るので、TTL などで削除する必要がある。`expire` が無期限（`cacheLife` を省いた場合など）のエントリにはこのハンドラは TTL を付けないので、Redis の `maxmemory-policy` などで上限も決めておく（[cacheHandlers](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheHandlers)）

関数がデプロイ後の再利用の対象になっているかは、`next build` 後の manifest で関数ごとに `durability` があるかで確認できます（Next.js の内部ファイルなので、形式は 16.5.0 時点のものです）。

## 参考リンク

- [Next.js 16.5 | Next.js](https://nextjs.org/blog/next-16-5)
- [Directives: use cache: remote | Next.js](https://nextjs.org/docs/app/api-reference/directives/use-cache-remote)
- [Directives: use cache（Cache keys） | Next.js](https://nextjs.org/docs/app/api-reference/directives/use-cache#cache-keys)
- [next.config.js: cacheHandlers | Next.js](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheHandlers)
- [Self-hosting: Server Functions encryption key | Next.js](https://nextjs.org/docs/app/guides/self-hosting#server-functions-encryption-key)
