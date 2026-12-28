---
title: パスワードはSHA-256でハッシュ化すれば、漏れても安全？
tags:
  - Security
  - password
  - ハッシュ
  - argon2
  - sha256
private: false
updated_at: '2026-12-28T09:20:40+09:00'
id: d828cf77b9f4998925ba
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

WebアプリのパスワードはSHA-256でハッシュ化しておけば大丈夫でしょうか。bcryptやArgon2idとは何が違うのでしょうか。

パスワードの漏洩事故は今も起きています。漏れないようにするのはもちろん、漏れたときのことも考えて保存方法を選びたいところです。

結論からいうと、SHA-256だけでは不十分です。計算が速いので、データが漏れると、攻撃者にパスワードの候補を次々に試されてしまいます。

そこで、**漏れたデータからパスワードを当てられるまでの時間を、どれだけ延ばせるか**で6つの方式を比べました。新しく作るアプリなら、私はまず **Argon2id** を選びます。ほかの方式を選ぶ場面は[6章の早見表](#6-新しく作るアプリならargon2idを選ぶ)にまとめています。

## 1. ハッシュ化しても、漏れたあとにパスワードを推測されることがある

ハッシュ化とは、データを決まった計算で別の値（ハッシュ値）に変換することです。ハッシュ値から元のパスワードを計算で戻すことは、現実的にはできません。

アプリは一般的に、パスワードの代わりにハッシュ値を保存します。ログインのときは、入力されたパスワードを同じ方法でハッシュ化して、保存した値と一致するかを比べます。

元に戻せないなら、漏れても平気に思えます。ところが、攻撃者は元に戻さなくても、パスワードを当てられることがあります。

1. `password123` のような、ありそうなパスワードを候補として選ぶ
2. 候補をハッシュ化する
3. 漏れたハッシュ値と比べる。一致したら、その候補が正解

これを、当たるまで繰り返します。攻撃者は漏れたデータを使って自分のコンピューターで試すので、アプリ側の「5回間違えたらロックする」という対策は効きません。このような攻撃を**オフライン攻撃**といいます。

攻撃者が自分のコンピューターで試すのを、アプリ側から止めることはできません。保存方式の選び方でできるのは、**当てられるまでの時間を延ばすこと**です。その間に漏洩に気づけば、パスワードの変更を呼びかけられます。

そこで、候補を1つ試すたびに、時間やメモリがたくさんかかる方式を選びます。本人のログインなら計算は1回で済みますが、攻撃者は候補が100万個あれば100万回計算することになります。

6つの方式は何ができるかで3つに分かれます。次の図では、下の段ほど攻撃者を遅らせる手段が増えます。

![SHA-256とSHA3-256は、1回の計算を遅くすることも、メモリを使わせて同時に試せる数を減らすこともできない。PBKDF2とbcryptは1回の計算を遅くすることだけができる。scryptとArgon2idは両方できる。](https://raw.githubusercontent.com/yamazaki-yuki-23/qiita-tech-blogs/main/assets/2026-12-password-hashing/methods-compare.png)

## 2. SHA-256は速すぎてパスワードの保存に向かない

SHA-256は、データが書き換えられていないかの確認など、幅広い用途に使われるハッシュ関数です。短い時間で計算できます。

パスワードの保存では、この速さが仇となります。攻撃者も候補を次々に試せるからです。[NISTの認証ガイドライン](https://pages.nist.gov/800-63-4/sp800-63b.html)は、攻撃者が手元で1秒間に何十億回もハッシュ値を計算できると説明しています。

では、100万個の候補を試すと、どれくらいの時間がかかるでしょうか。SHA-256は攻撃用の機器で1秒に10億回計算できると仮定し、Argon2idは手元のMacで1件ずつ測った時間（[8章](#8-ログインが重なるときはサーバーのメモリを確認する)）を使って計算しました。

| 方式 | 候補1つあたりの時間 | 100万個を試す時間 |
| --- | --- | --- |
| SHA-256 | 10億分の1秒 | 約0.001秒 |
| Argon2id（メモリ19 MiB、反復2回） | 11.4ミリ秒 | 約3時間 |

SHA-256は機器全体の速さ、Argon2idは1件ずつ計算した速さです。条件が違うので、差の大きさをつかむための目安と考えてください。Argon2idも、攻撃者がたくさんの候補を同時に試せば、3時間より短くなります（3章と4章で説明します）。

ログインする本人が待つのは1回分の11.4ミリ秒なので、遅いとはほとんど感じません。一方、攻撃者が100万個の候補を1つずつ試すと、約3時間かかります。

しかも、SHA-256には1回の計算を遅くする設定がありません。別の仕組みで作られたSHA3-256に替えても、この点は同じです。

## 3. PBKDF2とbcryptは計算を繰り返して1回を遅くする

1回の計算が速いなら、何度も繰り返せば時間がかかります。PBKDF2とbcryptは、この考え方の方式です。

- **[PBKDF2](https://www.rfc-editor.org/rfc/rfc8018.html#section-5.2)**：SHA-256などを使う計算を、指定した回数だけ繰り返します。60万回に設定すれば、候補を1つ試すのに60万回の計算が必要です。
- **[bcrypt](https://man.openbsd.org/crypt)**：「コスト」という数字で回数を決めます。回数は「2のコスト乗」です。コスト10なら2の10乗で1,024回、コスト11なら2の11乗で2,048回になります。

60万回と1,024回なら、PBKDF2のほうが時間がかかりそうに見えます。でも、繰り返す計算の種類が違い、1回あたりにかかる時間も違うので、回数だけでは比べられません。

実際に手元のMacで30回ずつ測ると、中央値はPBKDF2（SHA-256、60万回）が約62ミリ秒、bcrypt（コスト10）が約52ミリ秒でした。回数は約600倍違うのに、時間の差は約1.2倍です。測定に使ったコードは8章の最後に載せています。

ただし、1回の計算を遅くしても、攻撃者はGPUなどを使ってたくさんの候補を同時に試せます。1個のときと同じ速さで1,000個を同時に試せるなら、かかる時間は1,000分の1になります。図は候補が8個の例です。

![候補8個を1個ずつ試すと8回分の時間がかかる。8個を同時に試すと1回分の時間で終わる。](https://raw.githubusercontent.com/yamazaki-yuki-23/qiita-tech-blogs/main/assets/2026-12-password-hashing/parallel-guess.png)

PBKDF2とbcryptは、scryptやArgon2idに比べて使うメモリが少ないので、同時に試す数を増やしやすい方式です。たとえばbcryptが計算に使うのは[約4 KiB](https://www.usenix.org/system/files/conference/woot14/woot14-malvoni.pdf)なので、1,000個分でも約4 MiBで済みます。

なお、メモリが少なければGPUで必ず速くなるわけではありません。同じ論文によると、2014年時点では、bcryptを計算する速さはGPUでもCPUと同じくらいでした。

## 4. scryptとArgon2idはメモリも使って同時に試せる数を減らす

scryptとArgon2idは計算の途中結果をメモリに書き込み、あとで何度も読み出します。そのため、設定どおりに計算するなら、候補を1つ試すたびにまとまった量のメモリが必要です。

たとえば、Argon2idのメモリを19 MiBに設定したとします。候補を1,000個同時に試すには、`19 MiB × 1,000 = 19,000 MiB`（約18.6 GiB）が必要です。計算の速い機器を用意しても、メモリが足りなければ、同時に試せる数を増やしにくくなります。[メモリを減らして計算する方法](https://www.rfc-editor.org/rfc/rfc9106.html#section-7.2)もありますが、代わりに計算が増えます。

![1,000個を同時に試すときに必要なメモリ。bcryptは1個あたり約4 KiBで合計約4 MiB。19 MiBに設定したArgon2idは合計約18.6 GiB。](https://raw.githubusercontent.com/yamazaki-yuki-23/qiita-tech-blogs/main/assets/2026-12-password-hashing/memory-compare.png)

つまり、**計算を繰り返すのは1回を遅くするため、メモリを使うのは同時に試せる数を減らすため**です。

では、scryptとArgon2idは何が違うのでしょうか。私が注目したのは設定の決め方です。

- **[scrypt](https://www.rfc-editor.org/rfc/rfc7914.html#section-5)**：`N` という数字を指定します。bcryptのコストと同じく、大きくするほど計算に時間がかかりますが、`N` の場合は使うメモリも一緒に増えます。`N` を2倍にすると、時間もメモリも約2倍です。
- **[Argon2id](https://www.rfc-editor.org/rfc/rfc9106.html#section-3.1)**：メモリの量と、計算を繰り返す回数を別々に決められます。メモリの量を変えずに回数を2倍にすると、時間だけが約2倍になります。

scryptでも、`p` という別の数字を増やし、増えた分を順番に計算すれば、メモリをほぼ増やさずに計算を増やせます。ただ、Argon2idは「メモリの量」と「繰り返す回数」がそのまま設定になっているので、「メモリは19 MiBまで」と決めてから回数を増やす、という調整がしやすいです。

[OWASPのガイド](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)もArgon2idを第一候補に挙げ、使えない場合にscryptを勧めています。この2つの理由から、私はArgon2idを先に選びます。

## 5. ソルトは1回の計算で全員分を調べられるのを防ぐ

AさんとBさんがたまたま同じ `password123` で登録したとします。そのままハッシュ化すると、2人のハッシュ値は同じになります。攻撃者は `password123` を1回計算するだけで、2人とも当てられます。

これを防ぐのが**ソルト**です。ユーザーごとに違うランダムな値を、パスワードに混ぜてからハッシュ化します。SHA-256で計算すると、次のようになりました。

| ユーザー | パスワード | ソルトなしのハッシュ値 | ソルト | ソルトを混ぜたハッシュ値 |
| --- | --- | --- | --- | --- |
| Aさん | `password123` | `ef92b778…` | `x7Kp` | `264dba95…` |
| Bさん | `password123` | `ef92b778…` | `Qm3d` | `20c867b2…` |

ソルトは見やすいように短くし、パスワードの前につなげて計算しました。実際にはもっと長いランダムな値を使います。

同じパスワードでも、ソルトが違えばハッシュ値も変わります。攻撃者はAさんのソルトで1回、Bさんのソルトでもう1回と、1人ずつ計算しなければなりません。3人なら3回です。

![ソルトなしなら、1回計算した結果を3人分の保存値と比較できる。ソルトが全員違えば3回の計算が必要。1人だけならどちらも1回。](https://raw.githubusercontent.com/yamazaki-yuki-23/qiita-tech-blogs/main/assets/2026-12-password-hashing/salt-count.png)

また、ソルトがないと、攻撃者はよくあるパスワードのハッシュ値を前もって計算しておけます。漏れた値と見比べるだけで当てられますが、ランダムなソルトを混ぜれば、この準備は役に立ちません。

ソルトは、7章で使うライブラリならハッシュ化のたびに自動で作られるので、自分で用意する必要はありません。作られたソルトはハッシュ値と一緒にDBへ保存します。ログインのときに、入力されたパスワードへ同じソルトを混ぜて計算し、保存した値と比べるためです。

一緒に保存すると、漏れるときも一緒です。それでも、1人ずつ計算する手間はなくならないので、ソルトの効果は残ります。

ただし、攻撃者が1人だけを狙うなら、候補1つにつき計算は1回です。SHA-256にソルトを足しただけでは、その1回が速いままです。そのため、**ソルトと、1回の計算に時間やメモリがかかる方式の両方**を使います。

## 6. 新しく作るアプリならArgon2idを選ぶ

[OWASPのパスワード保存ガイド](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)をもとに、どの方式をいつ選ぶかを表にしました（2026年12月時点）。

| 方式 | 選ぶ場面 | 最低限の設定 |
| --- | --- | --- |
| **Argon2id** | 新しく作るアプリ | メモリ19 MiB、反復2回、並列度1 |
| scrypt | Argon2idを使えないとき | `N=131072`、`r=8`、`p=1`（メモリ約128 MiB） |
| bcrypt | 既存システムで、Argon2idもscryptも使えないとき | コスト10 |
| PBKDF2 | 米国の規格FIPS 140への対応が必要なとき | HMAC-SHA256で60万回 |
| SHA-256、SHA3-256 | 単体では使わない | なし |

「反復」は計算を繰り返す回数、「並列度」は1件の計算をいくつに分けて同時に進めるかです。scryptの `N`、`r`、`p` は、計算にかかる時間やメモリの量を決める設定です。表の値は最低ラインなので、サーバーに余裕があれば上げます。OWASPはArgon2idとscryptについて、メモリを減らす代わりに計算を増やす、同じ水準の設定も挙げています。

Argon2idを選んでも、絶対に当てられないわけではありません。`password123` のように最初の100個で試されそうなパスワードなら、1回11.4ミリ秒でも1秒ほどで当てられます。よく使われるパスワードは登録時と変更時に断りましょう。[NISTのガイドライン](https://pages.nist.gov/800-63-4/sp800-63b.html#passwordver)もこれを必須としています。

bcryptを使っている場合は、パスワードの長さにも注意してください。多くの実装では72バイトまでしか扱えず、1文字3バイトの日本語なら24文字で上限です。超えた分は[無視される](https://github.com/kelektiv/node.bcrypt.js/blob/v6.0.0/README.md)ことも、[エラーになる](https://github.com/pyca/bcrypt/blob/5.0.0/README.rst)こともあるので、登録時と変更時に長さを確認します。

## 7. PythonでArgon2idを使って保存・照合する

実際に使うときはライブラリに任せます。Pythonなら [argon2-cffi](https://argon2-cffi.readthedocs.io/en/stable/api.html) があります。次のコマンドはmacOSやLinuxの場合です。

```bash
python3 -m venv .venv
.venv/bin/python -m pip install argon2-cffi==25.1.0
```

登録時は `hash()`、ログイン時は `verify()` を使います。

```python
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

ph = PasswordHasher()

# 登録時：この文字列をDBに保存する
stored_hash = ph.hash("example-only")

# ログイン時：DBから読み出した文字列と、入力されたパスワードを渡す
try:
    ph.verify(stored_hash, "example-only")
    print("ログイン成功")
except VerifyMismatchError:
    print("パスワードが違います")
```

パスワードが違うとき、`verify()` は `False` を返すのではなく例外を送出します。保存した文字列が壊れていると、`InvalidHashError` など別の例外になることもあります。

ソルトは `hash()` が毎回新しく作ります。同じパスワードを2回ハッシュ化してみると、結果は別々になりました。それでも、`verify()` ではどちらも一致します。

![同じ入力でもソルトとハッシュ値は2回とも異なる。元のパスワードで照合すると、どちらも一致した。](https://raw.githubusercontent.com/yamazaki-yuki-23/qiita-tech-blogs/main/assets/2026-12-password-hashing/two-saves.png)

これは、保存する文字列に、照合に必要な情報がすべて入っているからです。

```text
$argon2id$v=19$m=65536,t=3,p=4$<ソルト>$<ハッシュ値>
```

`m` はメモリの量（65,536 KiB = 64 MiB）、`t` は反復回数、`p` は並列度です。`v` はArgon2のバージョンを表します。argon2-cffi 25.1.0では、何も指定しなければ、このように表の最低ラインより高い設定になります。

### 設定や方式をあとから変える

設定を変えるときは、`PasswordHasher` に値を渡します。次のコードは、サーバーのメモリが足りないときに、6章の最低ラインまで下げる例です。足りているなら、何も指定しないほうが高い設定になります。`memory_cost` はKiB単位です。

```python
# メモリ19 MiB、反復2回、並列度1
ph = PasswordHasher(memory_cost=19 * 1024, time_cost=2, parallelism=1)
```

設定を変えても、保存済みのデータは元の設定で照合できます。ログインに成功したときに `ph.check_needs_rehash(stored_hash)` が `True` なら、入力されたパスワードを `ph.hash()` でハッシュ化し直して保存します。これで新しい設定に切り替わります。

SHA-256やbcryptからArgon2idへ移すときは、`ph.verify()` では照合できません。ログイン時に元の方式で照合し、成功したら、入力されたパスワードを `ph.hash()` でハッシュ化して保存し直します。

ただし、ログインしていない人のデータは古い方式のまま残ります。[OWASPのガイド](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#upgrading-legacy-hashes)は対処の方法を2つ挙げています。

- **古いハッシュ値を削除する**：長く使われていないアカウントが対象です。次のログイン時に、パスワードを再設定してもらいます。
- **古いハッシュ値を、Argon2idでさらにハッシュ化する**：元のパスワードがわからなくても、全員分をまとめて置き換えられます。ログイン時は、入力されたパスワードを元の方式でハッシュ化し、その結果を `ph.verify()` で照合します。

2つ目の方法では、パスワードを直接ハッシュ化した場合より破られやすくなることがあります。ログインに成功したら、入力されたパスワードを `ph.hash()` で直接ハッシュ化し、その値に置き換えましょう。

それまでの間も照合できるように、元の方式で使ったソルトと設定（bcryptのコストなど）は残しておきます。bcryptの保存文字列は、コスト、ソルト、ハッシュ値が1本につながっています。残すのは、`$2b$10$` のような先頭部分と、続く22文字のソルトまでです。

直接ハッシュ化したデータと見分けられるように、どちらの方法で保存したかもDBに記録します。

一方、古いハッシュ値そのものは置き換えたあとに残しません。残しておくと、漏れたときに、Argon2idより先にそちらを狙われるからです。

## 8. ログインが重なるときはサーバーのメモリを確認する

Argon2idは攻撃者だけでなく自分のサーバーのメモリも使います。ログインが重なったときに足りるかを確認しておきましょう。

照合に使えるメモリが256 MiBあり、1件に19 MiB使うとします。20件が同時に来ると `19 MiB × 20 = 380 MiB` で、足りません。この計算では、同時に照合できるのは13件までです。

![作業用メモリの計算例。20件を同時に照合すると380 MiBで上限256 MiB（13件）を超える。5件ずつなら95 MiBで、残り15件は順番待ちになる。](https://raw.githubusercontent.com/yamazaki-yuki-23/qiita-tech-blogs/main/assets/2026-12-password-hashing/concurrent-memory.png)

7章の最初のコードのように設定を指定しなければ、1件64 MiBなので、20件なら1,280 MiBです。足りないときは次の2つを検討します。

- **同時に計算する件数を制限する**：図のように5件ずつ処理して、残りは順番を待ってもらいます。
- **1件のメモリを減らし、反復を増やす**：[OWASPのガイド](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#argon2id)は19 MiB・反復2回と12 MiB・反復3回を、同じ水準の設定として挙げています。

### メモリを減らして反復を増やしても、照合時間はほぼ同じだった

2つ目の方法だと、照合が遅くならないか気になりました。そこで、手元のMacで30回ずつ測りました。

| メモリ | 反復 | 照合時間（中央値） |
| --- | --- | --- |
| 19 MiB | 2回 | 11.4ミリ秒 |
| 19 MiB | 3回 | 17.1ミリ秒 |
| 12 MiB | 3回 | 10.7ミリ秒 |

19 MiBのまま反復を増やすと遅くなりますが、12 MiBに減らせば元の時間とほぼ同じです。Argon2idは指定したメモリ全体を反復の回数だけ処理します。時間がほぼ同じになったのは、`19 × 2 = 38` と `12 × 3 = 36` で処理する量が近いためと考えられます。

ただし、これは1件ずつ測った結果です。自分のアプリでは、本番に近い環境で同時にログインを試し、メモリの使用量と、最後の1件が終わるまでの時間を確認してください。

<details>
<summary>3章と8章の測定に使ったコードと環境</summary>

どちらもApple M3 Max、macOS 26.7.3、Python 3.13.17で測りました。

**8章：Argon2idの設定ごとの照合時間**

argon2-cffi 25.1.0を使い、並列度は1にしました。`memory_cost` はKiB単位なので、MiBの値を1,024倍しています。次のコードを `measure.py` として保存し、`.venv/bin/python measure.py` で実行します。

```python
from statistics import median
from time import perf_counter

from argon2 import PasswordHasher

password = "example-only"
for mib, t in [(19, 2), (19, 3), (12, 3)]:
    ph = PasswordHasher(memory_cost=mib * 1024, time_cost=t, parallelism=1)
    saved = ph.hash(password)
    other = ph.hash(password)
    print(saved == other, ph.verify(saved, password), ph.verify(other, password))

    times = []
    for _ in range(30):
        start = perf_counter()
        ph.verify(saved, password)
        times.append((perf_counter() - start) * 1000)
    print(f"{mib} MiB, t={t}: {median(times):.1f} ms")
```

最初に表示される `False True True` は、同じパスワードでも保存する文字列は異なり、どちらも照合に成功したことを表します。

**3章：PBKDF2とbcryptの計算時間**

PBKDF2はPython標準の `hashlib`、bcryptはbcrypt 5.0.0を使いました。先にbcryptをインストールします。

```bash
.venv/bin/python -m pip install bcrypt==5.0.0
```

次のコードを `measure_repeat.py` として保存し、`.venv/bin/python measure_repeat.py` で実行します。

```python
import hashlib
import os
from statistics import median
from time import perf_counter

import bcrypt

password = b"example-only"
pbkdf2_salt = os.urandom(16)
bcrypt_salt = bcrypt.gensalt(10)  # コスト10


def measure(name, func):
    times = []
    for _ in range(30):
        start = perf_counter()
        func()
        times.append(perf_counter() - start)
    print(f"{name}: {median(times) * 1000:.1f}ミリ秒")


measure("PBKDF2", lambda: hashlib.pbkdf2_hmac("sha256", password, pbkdf2_salt, 600_000))
measure("bcrypt", lambda: bcrypt.hashpw(password, bcrypt_salt))
```

</details>

## まとめ

この記事では、**漏れたあとに、当てられるまでの時間をどれだけ延ばせるか**に注目して、パスワードの保存方式を比べました。攻撃者が早く当てようとする方法ごとに、対策があります。

| 攻撃者のやり方 | 対策 |
| --- | --- |
| 候補を次々に試す | 計算を繰り返して、1回を遅くする |
| たくさんの候補を同時に試す | 計算に使うメモリを増やす |
| 1回の計算で全員分を調べる | ユーザーごとに違うソルトを使う |

この3つは、scryptでもArgon2idでもできます。新しく作るアプリで私がまずArgon2idを選ぶのは、OWASPが第一候補に挙げていて、メモリの量と繰り返す回数をサーバーに合わせて設定しやすいからです。

もちろん、方式を選ぶときに見るのは当てられるまでの時間だけではありません。FIPS 140のような規格への対応、使っている言語やライブラリが対応しているか、サーバーのメモリが足りるかも確認して決めます。

さらに守りを重ねるなら、DBとは別の場所に保管した秘密の値も使ってハッシュ化する、[ペッパー](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#peppering)という方法があります。DBだけが漏れた場合、攻撃者は秘密の値を知らないので、候補を試しても正解かどうかを確かめられません。

ただし、ハッシュ化は保存データが漏れたときの備えです。偽のログイン画面で盗まれるのを防ぐには、パスキーなど別の対策も必要です。

まずは、自分のアプリがどの方式でパスワードを保存しているかを確認してみてください。
