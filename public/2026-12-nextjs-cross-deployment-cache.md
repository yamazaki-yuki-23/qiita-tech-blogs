---
title: '【Next.js 16.5】''use cache: remote'' のキャッシュがデプロイ後も再利用される条件を検証した'
tags:
  - Next.js
  - React
  - Redis
  - Cache
  - TypeScript
private: false
updated_at: '2026-12-14T07:09:06+09:00'
id: 26f848d3a033c926fc44
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## TL;DR

Next.js 16.5 の Cross-deployment caching で、`'use cache: remote'` のキャッシュがデプロイ後も再利用されるようになりました。ただし、次の5つに注意が必要です。

- 再利用するかは**ファイル単位**で決まる。同じファイルの別の関数に関わる変更でも、一緒に作り直しになる
- ファイルかその import 先に `process.env[name]` が1か所あると、そのファイルの関数はすべてデプロイごとに作り直しになる
- キーに入る環境変数の値は起動時のもの。ただし `process.env[name]` で読む関数は、環境変数を変えて再起動しても前の値を返す
- `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` を固定しないと、`.next/cache` を残さないビルド（CI や Docker でよくある構成）では毎回作り直しになる
- デプロイでキャッシュが消えなくなるので、すぐ反映したいデータは `updateTag` などで明示的に無効にする

## はじめに

`'use cache: remote'` を Redis などでセルフホスト運用している人、検討している人に向けた記事です。

Next.js 16.5 で入った Cross-deployment caching を Redis を使ったセルフホスト環境で試すと、キャッシュが再利用されない場面がいくつもありました。この記事では、その条件を検証した結果を TL;DR の5つの注意点に沿って説明します。

検証に使ったコードは次のリポジトリにあります。

https://github.com/yamazaki-yuki-23/nextjs-cross-deploy-cache-playground

## 前提：`'use cache: remote'` とは

この記事で検証する Cross-deployment caching は `'use cache: remote'` に関わる機能なので、先にこちらを説明します。Next.js 16 では、`cacheComponents: true` を設定すると、関数の先頭に `'use cache'` と書くだけで戻り値をキャッシュできます。`'use cache'` は、既定ではサーバーのメモリに保存します。

`'use cache: remote'` は、`remote` という名前のキャッシュハンドラ（キャッシュを読み書きするモジュール）に保存する指定です。ハンドラの保存先を Redis などにすると、全サーバーでキャッシュを共有できます。ハンドラを登録しなければメモリに保存され、デプロイ後の再利用も起きません。

![左は 'use cache' で、サーバー1とサーバー2がそれぞれメモリにキャッシュを持ち、再起動やデプロイで消える。右は 'use cache: remote' で、2台のサーバーが Redis などの外部ストアを共有する](https://raw.githubusercontent.com/yamazaki-yuki-23/qiita-tech-blogs/main/assets/2026-12-nextjs-cross-deployment-cache/remote.png)

セルフホストでは、ハンドラを自作するかコミュニティ製のものを用意して `next.config.ts` に登録します。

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

`next start` はハンドラのファイルをビルドせずに読み込みます。ハンドラを `.ts` で書くなら、型除去が既定で有効な Node.js 22.18 以降が必要です。型除去では `enum` は使えず、型だけの import は `import type` で書きます。

## Cross-deployment caching とは

Cross-deployment caching は、`'use cache: remote'` のキャッシュを、次のデプロイでもそのまま使う機能です。対象は Turbopack でビルドした本番環境で、Next.js 16.5 から使えます。`cacheHandlers.default` に外部ストアのハンドラを設定すれば `'use cache'` も同じ仕組みで再利用されますが、この記事では `remote` だけを検証しました。

16.4 までは、キャッシュのキーにビルド ID が入っていました。ビルド ID はビルドのたびに変わるので、関数を変えていなくてもデプロイ直後は前のキャッシュが見つかりません。

[16.5](https://nextjs.org/blog/next-16-5#cross-deployment-caching) では、ビルド ID の代わりに次の2つがキーに入ります。

- 関数を置いたファイルと、その import 先（import 先の import 先も含む）のコードのハッシュ
- そこで読む環境変数の値のハッシュ

コードと環境変数が同じなら、次のデプロイでも同じキーになります。

![16.4 までは2回目のデプロイでビルド ID が変わり、キャッシュが見つからない。16.5 からはコードのハッシュと環境変数の値が同じなので、キャッシュが見つかる](https://raw.githubusercontent.com/yamazaki-yuki-23/qiita-tech-blogs/main/assets/2026-12-nextjs-cross-deployment-cache/deploy-key.gif)

キーには Next.js のバージョンも入るので、Next.js を更新したデプロイでは一度すべて作り直しになります。また、[公式ドキュメント](https://nextjs.org/docs/app/api-reference/directives/use-cache#cache-keys)によると、`next build --webpack` と `next dev` では 16.4 までと同じくビルド ID がキーに入ります（`next.config` で `deploymentId` を設定していればその値。この記事では未検証）。

## 検証の方法

`next build` から `next start` までを1回のデプロイとし、Redis は動かしたままデプロイを繰り返しました。ハンドラは Redis に保存するだけの最小限のもので、TypeScript で書いています。

| 項目 | バージョン |
|---|---|
| Next.js | 16.5.0（Turbopack） |
| Node.js | 26.12.0 |
| Redis | 8.6.1 |

キャッシュする関数は5つです。どれも `cacheLife("days")` を指定し、1秒待ってから実行した時刻を返します。

| 関数 | ファイル | 内容 |
|---|---|---|
| A | `lib/data.ts` | `lib/format.ts` を import する |
| B | `lib/data.ts` | `process.env.GREETING` を読む |
| C | `lib/dynamic-env.ts` | `process.env[name]` で `GREETING` を読む |
| D | `lib/split/report.ts` | A と同じ処理を別ファイルに置いたもの |
| E | `lib/split/greeting.ts` | B と同じ処理を別ファイルに置いたもの |

次の順にデプロイしました。変更は戻さず、次の手順に引き継ぎます。

1. 初回デプロイ（`GREETING=hello`）
2. キャッシュする関数と無関係な `app/about/page.tsx` だけを変更
3. `lib/format.ts`（A と D が import）だけを変更
4. コードはそのままで `GREETING=bye` にする
5. `GREETING=hello` に戻す
6. ビルドせず、`GREETING=bye` で `next start` だけをやり直す

<details><summary>手元で試す場合</summary>

Node.js 22.18 以降、Docker、`curl`、`openssl` を用意して次を実行します。`scenario.sh` と `encryption-key.sh` は最初に Redis の全データを消します。

```bash
git clone https://github.com/yamazaki-yuki-23/nextjs-cross-deploy-cache-playground
cd nextjs-cross-deploy-cache-playground
npm install
docker compose up -d                # Redis を起動（127.0.0.1:6379）
./scripts/scenario.sh               # 手順1〜6
./scripts/encryption-key.sh         # 暗号化キーの検証
./scripts/same-file-dynamic-env.sh  # 同じファイルで process.env[name] を使うと manifest の durability が消えることの確認（Redis は使わない）
```

</details>

## 結果

「再利用」は、前のどれかのデプロイで作ったキャッシュを使ったことを表します。トップページに表示した各関数の時刻と、ハンドラのログの `HIT` / `MISS` で判定しました。

![手順2〜6の結果の表。無関係なページの変更ではC以外が再利用。lib/format.ts の変更では E 以外が作り直しで、B は巻き込まれた。GREETING=bye では D 以外が作り直しで、A は巻き込まれた。hello に戻すと C 以外が再利用。ビルドせず bye で再起動するとすべて再利用されたが、C の値は hello のままだった](https://raw.githubusercontent.com/yamazaki-yuki-23/qiita-tech-blogs/main/assets/2026-12-nextjs-cross-deployment-cache/matrix.png)

手順2では、ビルド ID が変わっても A、B、D、E は再利用されました。これが 16.5 で加わった動作です。予想と違った点を、次の章から1つずつ説明します。

## 注意点1：同じファイルの関数は一緒に作り直しになる

B は `lib/format.ts` を使っていないのに、手順3で作り直しになりました。A は `GREETING` を読んでいないのに、手順4で作り直しになりました。どちらも変更の影響を受ける関数と同じ `lib/data.ts` にあったためです。別ファイルの D と E は、関係する変更のときだけ作り直しになりました。

![lib/data.ts の A と B は、format.ts の変更でも GREETING の変更でも一緒に作り直しになる。別ファイルの D と E は、関係する変更のときだけ作り直しになる。lib/data.ts に process.env[name] を足すと、A と B もビルド ID のキーに戻る](https://raw.githubusercontent.com/yamazaki-yuki-23/qiita-tech-blogs/main/assets/2026-12-nextjs-cross-deployment-cache/file-unit.gif)

図の最後のコマ（`process.env[name]` を足した場合）は、注意点2で説明します。

理由はビルド結果の `.next/server/server-reference-manifest.json` で分かります。関数ごとの `durability` に、キーに使うコードのハッシュと環境変数の名前が記録されていて、A と B は同じ値でした。

<details><summary>manifest の確認方法と出力</summary>

```bash
npx next build
node -e 'const m=require("./.next/server/server-reference-manifest.json");for(const v of Object.values(m.node))console.log(v.filename,JSON.stringify(v.durability))'
```

出力を整え、`runtimeEnvVarsExistence` と Next.js 自身が読む環境変数（`NEXT_` などで始まるもの）を省くと次のようになります。

```text
lib/data.ts           codeHash: 826cba8c…  runtimeEnvVarsRead: ["GREETING"]   ← A
lib/data.ts           codeHash: 826cba8c…  runtimeEnvVarsRead: ["GREETING"]   ← B
lib/dynamic-env.ts    （記録なし）                                           ← C
lib/split/report.ts   codeHash: ff0f3696…  runtimeEnvVarsRead: []             ← D
lib/split/greeting.ts codeHash: 21a9e54d…  runtimeEnvVarsRead: ["GREETING"]   ← E
```

省いた変数もキーに入ります。`runtimeEnvVarsExistence` に入る変数（`NEXT_PRIVATE_DEBUG_CACHE` など）は値ではなく、未設定・偽・真のどれかがキーに入ります。このファイルは Next.js の内部ファイルで、形式は 16.5.0 のものです。`codeHash` は暗号化キーでも変わるので、手元の値は一致しません。また、Server Actions の暗号化キー（`encryptionKey`）が入っているので、そのまま共有しないでください。

</details>

対策は import 先や読む環境変数が違う関数を別ファイルに分けることです。

## 注意点2：`process.env[name]` があるとファイル全体が対象外になる

C は手順2でも作り直しになりました。上の manifest でも、C には `durability` がありません。`process.env[name]` のように環境変数を動的に読むと、16.4 までと同じくビルド ID がキーに入ります（[公式ドキュメント](https://nextjs.org/docs/app/api-reference/directives/use-cache-remote#when-entries-are-not-reused)）。`loadSettings(process.env)` のように `process.env` を丸ごと渡す書き方も同じです。

この判定もファイル単位です。最初の検証コードでは C を `lib/data.ts` に置いていて、無関係なページを変えただけで A と B まで作り直しになりました。manifest では、`lib/data.ts` の3つの関数すべてで `durability` が消えています。C を別ファイルに移すと、A と B は再利用されるようになりました。

対策は、キャッシュする関数のファイルとその import 先では `process.env.API_URL` のように名前で読むことです。

## 注意点3：環境変数の値は起動時のものが使われる

手順6では、ビルドし直さずに `GREETING=bye` で `next start` をやり直しました。A、B、E は手順4（`bye` のとき）のキャッシュに切り替わりました。キーに入るのは、ビルド時ではなく実行時の値です。

一方、C は手順5のキャッシュを使い、`hello` を返し続けました。C のキーはビルド ID で、環境変数の値が入らないためです。`cacheLife("days")` では、1日たって裏側で作り直されるまで古い値を返します。

## 注意点4：暗号化キーを固定しないと作り直しになる

manifest の環境変数の一覧には、Next.js 自身が読む `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY`（Server Actions の暗号化キー）も入っていました。無関係なページだけを変えながら、キーの渡し方を変えてデプロイした結果です。

| 暗号化キー | A、B、D、E |
|---|---|
| 前回と同じ値を同じ渡し方で渡す | 再利用 |
| 前回と違う値を渡す | 作り直し |
| 同じ値のまま、`next build` だけに渡していたのを `next start` にも渡す | 作り直し |
| 設定せず、`.next` を消してからビルド（`.next/cache` を残さない CI や Docker と同じ状態） | 作り直し |

キーは2か所でキャッシュのキーに影響します。

- **値**：`next build` に渡す値を変えると、manifest の `codeHash` が変わった（検証結果）
- **渡し方**：`next start` の時点で環境変数が未設定なら名前だけが、設定済みなら名前と値がキーに入る（[16.5.0 のソースコード](https://github.com/vercel/next.js/blob/v16.5.0/packages/next/src/server/use-cache/use-cache-wrapper.ts)）

キーを設定しない場合、Next.js は自動で作ったキーを `.next/cache/.rscinfo` に保存し、14日間は次のビルドでも使い回します（[ソースコード](https://github.com/vercel/next.js/blob/v16.5.0/packages/next/src/server/app-render/encryption-utils-server.ts)）。手元では再利用されても、`.next/cache` を残さないビルドでは毎回作り直しになります。公式ドキュメントは「ビルドごとに新しいキーを生成する」と説明していますが、16.5.0 の実装では `.next/cache` が残っていれば同じキーを使い回します。`.next/cache` を残すビルドでも、ソースコード上は14日を過ぎるとキーが作り直されるので、そのデプロイでは作り直しになるはずです（未検証）。

対策は、キーをシークレットとして保存し、毎回同じ値を同じ渡し方で渡すことです。[公式ドキュメント](https://nextjs.org/docs/app/guides/self-hosting#server-functions-encryption-key)では `next build` に渡すとビルド結果に埋め込まれるので、`next build` にだけ渡す形にそろえると分かりやすいです。暗号化キーは渡し方に関係なくビルド結果に入るので、`.next` や Docker イメージもシークレットと同じ範囲で管理します。

## 注意点5：キャッシュは自分で無効にする

デプロイでキャッシュが消えなくなったので、キーに入らない変更をしても、`cacheLife` で決めた期限が来るまで古い値が返ります。たとえば DB のスキーマや外部 API の応答形式を変えても、関数のファイルと import 先、環境変数、Next.js のバージョンが同じならキーは変わりません。

すぐ反映したいデータは、`cacheTag` でタグを付けておき、次の API で無効にします（ハンドラがタグに対応している場合）。

| 呼び出す場所 | API |
|---|---|
| Server Action | `updateTag(tag)` |
| Route Handler | `revalidateTag(tag, { expire: 0 })` |

`revalidateTag(tag, "max")` は古い値を返しながら裏側で作り直すので、すぐには反映されません。

ハンドラを自作する場合は、タグと削除も自分で実装します。Next.js はストアからエントリを消さないので、コードを変えて使われなくなった古いキーも残ります。今回の検証用ハンドラはタグに対応しておらず、`expire` を Redis の TTL にしているだけです。`cacheLife` を省くと `expire` が約136年（`4294967294` 秒）になり、実質的に期限切れで消えないので、Redis の `maxmemory-policy` などで上限も決めておきます（[cacheHandlers](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheHandlers)）。

## まとめ

関数がデプロイ後の再利用の対象になっているかは、`next build` 後の manifest で `durability` があるかで確認できます。再利用されないときは、次の3つを見直してください。

- 同じファイルに、別の import 先や環境変数を使う関数がないか
- ファイルかその import 先に `process.env[name]` がないか
- `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` の値と渡し方がデプロイごとに同じか

## 参考リンク

- [Next.js 16.5 | Next.js](https://nextjs.org/blog/next-16-5)
- [Directives: use cache: remote | Next.js](https://nextjs.org/docs/app/api-reference/directives/use-cache-remote)
- [Directives: use cache（Cache keys） | Next.js](https://nextjs.org/docs/app/api-reference/directives/use-cache#cache-keys)
- [next.config.js: cacheHandlers | Next.js](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheHandlers)
- [Self-hosting: Server Functions encryption key | Next.js](https://nextjs.org/docs/app/guides/self-hosting#server-functions-encryption-key)
