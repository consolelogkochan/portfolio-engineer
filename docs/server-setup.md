# サーバー構築手順書

## この文書は何か

（2026-10-24 に書き直した。それまでの文面は、下の「この節の変遷」に残している）

本番サーバーについて、**何を・なぜ・いつ決め、何を確かめたか**を記録したものです。判断と経緯の原本であり、学習の振り返りと、AI との協働の情報源として使います。

この文書が正しくなければならないのは、次の2つです。

- 経緯が残っていること
- 今の状態を誤読させないこと

サーバーを作り直すときに「前はこうした」という参考にはなりますが、同じ状態に到達することは保証しません。環境、時間の経過、プロジェクトごとの意図によって、同じ判断が成り立つとは限らないためです。再現できることは、この文書の目的ではなく、副次的なものです。

### 読み方

- **今の状態は、`docs/environment.md`（今の状態の一覧）と実物（本番のサーバー、リポジトリ）を見てください。** 今の状態の正は実物です
- この文書の値は、書いた時点の記載として読んでください。過去の実測や状態には、日付が添えてあります
- 判断を参考にするときは、同じ判断が今も成り立つかを確かめながら読んでください
- 持ち越し（まだ済んでいないこと）は、台帳 `docs/ledger.md` を見てください（2026-10-24 に足した）

### この節の変遷

この節も、経緯を書き換えない約束（下の「この文書の約束」）に従い、前の文面を残している。

**2026-08-19（7-3a。最初の版）**：目的は再現性だった。文面は次のとおり。

> この文書は、本番サーバーを構築した際の手順を再現可能な形で記録したものです。
> サーバーを作り直す必要が生じたとき、上から順に実行すれば同じ状態に到達できることを目標としています。

**2026-09-03（7-4a-2）**：通しでの実行検証は行わないと決め（Issue #27）、価値を判断の根拠に置いた。文面は次のとおり。

> 本番サーバーを構築したときの手順と、**その判断の根拠**を記録したものです。
>
> サーバーを作り直すときの出発点として使えますが、**上から順に実行すれば同じ状態に到達することは検証していません。** 通しでの実行検証は行わないと決めました（Issue #27）。理由は3つです。
>
> - 検証は、実行した時点の記録にしかならない。21節が、実測はその時点の記録にすぎず将来を保証しないと述べているが、通し検証もその例外ではない
> - 証明書に関わる節（33〜39節）は、名前が1つしか無いため複製して試せない。「全体を通しで検証した」という状態は原理的に作れない
> - 部分的にしか成立しない「検証済み」は、備えがあると思い込ませる分だけ危険である
>
> したがって、この文書の価値は判断の根拠にあります。何をしたかより、**なぜそうしたか、何を差し出して何を得たか**が書いてあります。作り直すときは、同じ判断が今も成り立つかを確かめながら読んでください。

**2026-10-24（7-8b-6）**：意義を、判断と経緯の記録に置き直した。再現性は副次的なものとし、今の状態を知るには `docs/environment.md` と実物を見る、という読み方を足した。あわせて、経緯の残し方・現在形の使い方・本番の設定の写しの書き方を、「この文書の約束」に足した。

## とくに古くなりやすい箇所

どの節の値も、書いた時点の記載です。とくに次の節は、時間が経つと古くなりやすいものです。

（2026-10-24 に見出しと前書きを直した。前の見出しは「そのまま流してはいけない箇所」、前書きは「次の節は、時間が経つだけで内容が古くなります。」で、上から順に実行することを前提にした言い方だった）

| 節 | 古くなる理由 |
|---|---|
| 13・18 | PHP・Composer のバージョン。導入した時点のものが書いてある |
| 21 | Node のバージョン。CI（`ci.yml`・`deploy.yml`）が指定する `node-version` と、`package.json` の `engines` が書いてある。サーバーには Node が無い（7-4e） |
| 16 | Ubuntu が配布する php.ini の既定値。版によって変わる。7-4f で加えた opcache・`pm.max_requests` などの実測値も、測定した時点のものである |
| 35・37 | certbot は snap で自動更新される。証明書の有効期間も短縮が予定されている |
| 37 | 残り日数の検知の閾値は、現在の有効期間を前提にしている |
| 1・7 | ConoHa のセキュリティグループと、cloud-init が配置するファイル |
| 34 | ムームードメインの管理画面の構造 |

## この文書の約束

### 参照の書き方

他の節を指すときは、その節の字句を引用せず、地の文で要約して**節番号だけを指します**。字句は表記ゆれと書き換えで照合が不安定になりますが、節番号は機械的に照合できるためです。

### バックアップの扱い

設定ファイルを変更する前に取ったバックアップ（`.bak`）は、**変更の検証が通った時点で削除します**。残す目的は戻せることですが、検証が通れば戻す理由が消えます。残したまま次の変更を加えると、どの時点のものか分からなくなり、元のファイルが更新されても追随しません。

配布元のファイルを無効化したもの（7節の `100-allowsshrsa.conf.disabled` など）は、自分が変更したファイルの控えではないため、対象外です。

### 節どうしの関係

ある節が別の節を指すとき、関係は3種類あります。軸は「**その節はいつ必要か**」です。

| 種類 | いつ必要か | 手順を順に行うと |
|---|---|---|
| 言及 | 不要。判断や記述に触れているだけ | 何も起きない |
| 前提 | その節より**前**に | その節で止まる |
| 維持依存 | その節の**後、継続的に** | 止まらない。達成した状態が後から黙って失われる |

（表の列の名前は 2026-10-24 に直した。前は「上から流すと」だった）

維持依存の一覧は40節にあります。

### 経緯を書き換えない（2026-10-24 に足した）

訂正や変更は、元の文を残し、その後ろに日付を添えて足します。何をいつ決め直したかを残すことが、この文書の役目だからです。書き換えると、前に何と書いてあり、なぜ変えたのかが読めなくなります。

これからの書き方の約束です。これより前の訂正には、元の文を書き換えたもの、印を付けずに書き換えたものもありますが、揃え直しません。

### 現在形で書くもの（2026-10-24 に足した）

現在形で書いてよいのは、今も成り立つと確かめた事実だけです。過去の実測や状態は、「（日付）の時点」を添えて書きます。過去の記録が今の説明に読めると、今の状態を誤読させるためです。

### 本番の設定の写し（2026-10-24 に足した）

本番の設定の中身をこの文書に写すときは、「写し」と明記し、本番と突き合わせる手段（全文を比べるコマンドなど）を添えます。正は本番にあり、写しは手で合わせるしかないため、突き合わせる手段が無いと、ずれたことに気づけません。

### 実測に日付を添える

測定・観測・調査の結果を書くときは、実測した日付を添えます。値は時間で古くなりますが、日付があれば「いつの時点のものか」が分かり、読む人が自分で判断できます。

設定値（そう設定したという値）は対象外です。設定値は時点ではなく仕様を表すため、日付が無くても古くなりません。

この約束より前に書かれた記録には遡及しません。後から日付を埋めれば推測になり、記録の質がかえって下がるためです。

伏せている情報は次の通りです。実際の値には置き換えず、プレースホルダのまま参照してください。

- IPアドレス → `<SERVER_IP>`
- サーバーのIPv6アドレス → `<SERVER_IPV6>`
- 旧サーバー（ロリポップ）のIPアドレス → `<LOLIPOP_IP>`
- 作業用ユーザー名 → `<USER>`
- 公開鍵の実体 → `<PUBLIC_KEY>`
- メールアドレス → `<EMAIL>`
- 運用者の所在地 → 書かない。時刻の判断に要るときは、タイムゾーン（UTC+7）だけを書く（2026-10-24 に足した）
- パスワード・パスフレーズは本文中に一切記載していません

ホスト名（`portfolio`）や設定の中身そのものは、手順書として機能させるため伏せていません。

### 動かすコマンドに伏せ字を入れない（2026-10-27 に足した）

これから書く手順では、動かすコマンドの中に伏せ字（`<USER>` など）を入れません。伏せ字は説明の文に置き、コマンドは変数で受けます。

```bash
user='<ここに作業用ユーザー名>'   # 説明：この行だけを、自分の値に書き換えて打つ
curl -s -u "$user" "https://new.ikshowcase.site/"
```

- 伏せ字をそのままコマンドに残して打つと、bash は `<` を入力の切り替えの記号と読み、コマンドが動かない
- 変数はダブルクォートで囲む（`"$user"`）。シングルクォートの中では展開されない

経緯（2026-10-27）：16節の `session.upload_progress.enabled` の確かめで、ワーカーの値を見るコマンドの打ち直しが2回あった。1回目は、伏せ字の `<USER>` をそのまま打ち、`curl` が動かなかった。2回目は、シングルクォートの中の `$user` が展開されず、401 になった。どちらも一時ファイルは次の行で消え、`git status` は出力なしだった。

これより前の節の手順にある伏せ字は、揃え直しません（「経緯を書き換えない」）。

---

## 1. 前提

- ConoHa VPS 3.0 / 2GB / 東京リージョン / Ubuntu 26.04 LTS
- 料金プラン：まとめトク6ヶ月
  - 理由：クレジットカードの更新時期を契約期間の内側に抱え込み、更新イベントの回数を減らすため
  - 注意：入金が確認できず契約満了を迎えるとサーバーが削除される（詳細は40節）
  - 【注記（2026-10-24）】この料金プランは、2026-08-19 の時点の記載である。契約の更新で変わりうる。今の契約は、ConoHa のコントロールパネルで見る

### オプションの選択と理由

| オプション | 選択 | 理由 |
|---|---|---|
| 自動バックアップ | 無効 | コード・コンテンツ・画像はすべてgitにあり、DBも無い。サーバー上に復元すべき固有データが存在しないため。※DBを載せる段階で再検討が必要<br><br>【更新（7-3d-2b）】7-3d-2aで`/etc/letsencrypt/`に秘密鍵とアカウント鍵が生成された。「サーバー上に復元すべき固有データが存在しない」は、字義どおりには成り立たなくなっている。<br><br>ただし判断（自動バックアップを無効にする）は維持する。これらはいずれも再生成可能であり、35節の手順を実行すれば証明書を取り直せるため。<br><br>注意：再発行にはレート制限がある（出典：同一の識別子の組に対して7日で5件。https://letsencrypt.org/docs/rate-limits/ ）。サーバーの作り直しを短期間に繰り返すと、証明書を取れずに詰まる可能性がある。<br><br>【訂正（2026-10-24）】「サーバー上に復元すべき固有データが存在しない」は、`.env` についても成り立たない。`.env`（`APP_KEY`・メール送信の API キー・問い合わせの送り先）はサーバーにしか無く、git に入らない（19節・20節）。自動バックアップを無効にする判断は維持する。`.env` を失ったときは、`APP_KEY` を作り直し（暗号化に使う値のため、作り直す前のセッションなどは無効になる。20節）、API キーは Resend で発行し直し（19節）、送り先は入れ直す。秘密の値をどこに控えておくかは、持ち越しの台帳で扱う |
| 追加ストレージ | 使用しない | 標準SSDで十分 |
| スタートアップスクリプト | 使用しない | 何がどう入ったか分からない状態を避け、自分で1つずつ入れて役割を理解するため |

### セキュリティグループ

`IPv4v6-SSH` / `IPv4v6-Web` / `IPv4v6-ICMP` を選択。

- ICMPを含める理由：pingが通らないと、繋がらないときに「ネットワークの問題か、SSHの問題か」を切り分けられない。観測できる手段を自分から捨てない
- 注意：`default` グループのみでは外部から接続できない

【追記（2026-12-17）】ConoHa の環境で、cloud-init の CVE-2026-122155（OpenStack の config drive の `admin_pass` が、誰でも読めるファイルに入っていた）の知らせが出た。cloud-init は直った版に上がっている。知らせには人が対処した（2026-12-17）。出典：Ubuntu の CVE のページ https://ubuntu.com/security/CVE-2026-122155 、USN-9759-1 https://ubuntu.com/security/notices/USN-9759-1 、cloud-init の勧告 https://github.com/canonical/cloud-init/security/advisories/GHSA-wc3f-vmp9-4rp3 （どれも 2026-12-17 に読んだ）

---

## 2. SSH鍵の準備（作業端末側）

**目的**：サーバーへの鍵認証に使う鍵ペアを、作業端末上で生成する。

```bash
ssh-keygen -t ed25519 -C "portfolio-vps" -f ~/.ssh/<KEY_NAME>
ssh-add --apple-use-keychain ~/.ssh/<KEY_NAME>
```

**期待する出力**：`~/.ssh/<KEY_NAME>`（秘密鍵）と `~/.ssh/<KEY_NAME>.pub`（公開鍵）が生成される。`ssh-add` はKeychainへの登録メッセージを返す。

### 判断と注意

- ed25519 を選ぶ（RSAより短く安全）
- パスフレーズを設定し、パスワードマネージャに必ず保存する
  - ※ 実際にパスフレーズを失い、鍵を作り直す事態が発生した
- 鍵はConoHaのコントロールパネルで生成させず、必ず作業端末で生成する（秘密鍵を生成した場所から動かさないため）
- 秘密鍵のパーミッションは `600` であること

---

## 3. 復旧経路の確認（SSHを触る前に必ず実施）

**目的**：SSH設定を変更する前に、SSHを経由しない復旧手段が実際に機能することを確認しておく。

**手順**：

1. コントロールパネル → サーバー → サーバー名 → 「コンソール」ボタン
2. `root` と契約時のパスワードで実際にログインする
3. `whoami` を実行して `root` と返ることを確認
4. 「テキスト送信」機能の場所を確認する（通常のコピー＆ペーストは不可）

**期待する出力**：コンソールにログインでき、`whoami` が `root` を返すこと。

### なぜ先にやるのか

- SSH設定の変更は「自分が入れなくなる」リスクを常に伴う
- 備えは「あること」ではなく「動くことを確認済みであること」
- 実際にこの経路が必要になる事態が発生した（鍵のパスフレーズ喪失）
- 備えは原因（設定ミス）ではなく結果（入れない状態）に対して設計する

最後の手段として、サーバーの再構築も可能である。

---

## 4. 初回ログインと初期状態の確認

**目的**：ネットワーク層の疎通と、サーバーが何も入っていない初期状態であることを確認する。

```bash
ping -c 4 <SERVER_IP>
ssh -i ~/.ssh/<KEY_NAME> root@<SERVER_IP>
cat /etc/os-release
free -h
df -h
php -v
nginx -v
```

**期待する出力**：

- `ping` が応答すること（ネットワーク層が生きている確認）
- Ubuntu 26.04 であること
- `php` / `nginx` は「command not found」であること（何も入っていない状態から始まることの確認）

---

## 5. システム更新

**目的**：既知の脆弱性・不具合を解消した状態からサーバー構築を始める。

```bash
apt update
apt list --upgradable
apt upgrade -y
systemctl reboot
```

### 方針

- いきなり更新せず、まず何が変わるかを見る
- 「kept back」や設定ファイルの上書き確認が出た場合は止めて確認する
- 再起動後、バナーから「再起動が必要」の表示が消えることを確認する

---

## 6. 作業用ユーザーの作成

**目的**：root直接ログインに依存しない、日常運用用のユーザーを作る。

```bash
adduser <USER>
usermod -aG sudo <USER>
groups <USER>
mkdir -p /home/<USER>/.ssh
echo '<PUBLIC_KEY>' > /home/<USER>/.ssh/authorized_keys
chown -R <USER>:<USER> /home/<USER>/.ssh
chmod 700 /home/<USER>/.ssh
chmod 600 /home/<USER>/.ssh/authorized_keys
```

【写し（2026-10-24 に注記）】このブロックで `authorized_keys` に書いた内容の写しで、正は本番にある。その後、30節で CI の鍵の行を足している。突き合わせるときは、`cat ~/.ssh/authorized_keys` の出力と比べる

**期待する出力**：`groups <USER>` に `sudo` が含まれること。

2026-10-09 から、`<USER>` は www-data の補助グループにも属する（22節）。

### 判断と注意

- ユーザー名に `admin` / `user` / `ubuntu` / `deploy` などのありふれた名前を使わない
- パスワードを設定する。sudo実行時の確認が、「鍵でログインできる」と「root権限を使える」の間の壁になる
- `usermod` の `-aG` の `-a`（append）を忘れると既存グループから外れる
- `.ssh` は `700`、`authorized_keys` は `600`。これが正しくないとSSHが鍵を拒否する（初回構築で最も多い詰まり方）

### 検証（重要）

- root接続を維持したまま、別ターミナルで新ユーザーのログインを試す
- 新しい経路が通ることを確認してから、古い経路を閉じる

---

## 7. SSH の安全化

### 事前調査（触る前に構造を把握する）

```bash
sudo ls -la /etc/ssh/sshd_config.d/
sudo cat /etc/ssh/sshd_config.d/*.conf
sudo grep -nE "^Include|PermitRootLogin|PasswordAuthentication|PubkeyAuthentication" /etc/ssh/sshd_config
systemctl status ssh --no-pager
```

**判明した事実**：

- ConoHaのイメージには `50-cloud-init.conf` があり、`PasswordAuthentication no` が最初から設定されている
- `100-allowsshrsa.conf` があり、`PubkeyAcceptedAlgorithms=+ssh-rsa` として非推奨の ssh-rsa（SHA-1署名）が再有効化されている
- メイン設定は `PermitRootLogin yes` になっている
- SSHは `ssh.socket` による起動（ポート番号は socket 側で決まる）
- `ssh.service` には `ExecStartPre=/usr/sbin/sshd -t` があり、設定が壊れていると起動に失敗する安全装置になっている

【注記（2026-10-24）】上の事実は、2026-08-19 の時点の事前調査のものである。`PermitRootLogin yes` などは、この節の設定で上書きする前の状態を指す。今の実効値は、下の検証の `sshd -T` で見る

### 設定ファイルの作成

```bash
sudo tee /etc/ssh/sshd_config.d/10-hardening.conf > /dev/null <<'EOF'
# 自分の判断による設定はこのファイルに集約する。
# sshd_config は「先に読まれた値が勝つ」ため、10- で始めて
# 50-cloud-init.conf や 100-*.conf より先に読ませる。

PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AllowUsers <USER>
EOF

sudo mv /etc/ssh/sshd_config.d/100-allowsshrsa.conf \
        /etc/ssh/sshd_config.d/100-allowsshrsa.conf.disabled
```

【写し（2026-10-24 に注記）】このブロックの `10-hardening.conf` は、本番に書いた内容の写しで、正は本番にある。突き合わせるときは、`sudo cat /etc/ssh/sshd_config.d/10-hardening.conf` の出力とこのブロックを全文で比べる

### 判断の理由

- 配布元のファイルを編集せず、自分の設定を独立したファイルに集約する（どれが自分の判断で、どれが事業者の初期設定かを分離するため）
- `KbdInteractiveAuthentication` も `no` にする理由：`PasswordAuthentication no` だけではPAM経由の別経路が残る場合がある
- `AllowUsers` を使う理由：禁止するものを列挙するのではなく、許可するものだけを列挙する。将来アプリ実行用ユーザーが増えたとき、それらがログイン可能になることを構造的に防げる
- `100-allowsshrsa.conf` は削除せずリネームする（`Include` は `*.conf` のみ読む）。必要になれば戻せる

【7-4d】この節は `sshd_config` 全体に効く設定である。7-4d で CI デプロイ用の鍵を1本追加し、その鍵に限っては `authorized_keys` 側の `command=` と `restrict` で実行できる操作を固定した。鍵ごとの制限の内容と理由は 30節に記録している。

### 検証

```bash
sudo sshd -t                # 文法チェック。無出力が正常
sudo sshd -T | grep -iE "^(permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication|allowusers|pubkeyacceptedalgorithms)"
sudo systemctl restart ssh
```

**期待する出力**：

```
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
allowusers <USER>
```

※ `pubkeyacceptedalgorithms` に `ssh-rsa`（単独）が含まれないこと。`rsa-sha2-256` / `rsa-sha2-512` はSHA-2署名なので残ってよい。

### 外部からの検証（3種類、既存接続を維持したまま実施）

```bash
ssh -i ~/.ssh/<KEY_NAME> <USER>@<SERVER_IP>        # → 成功すること
ssh -i ~/.ssh/<KEY_NAME> root@<SERVER_IP>          # → 拒否されること
ssh -o PubkeyAuthentication=no <USER>@<SERVER_IP>  # → パスワードを聞かれずに拒否
```

### 補足

sshdはユーザー名を先に判定し（`AllowUsers` / `PermitRootLogin`）、その後に鍵認証を行う。そのためroot接続の拒否は "Permission denied (publickey)" と表示されるが、実際は鍵ではなくユーザー名の段階で弾かれている。sshdは拒否理由を意図的に曖昧に返す。

---

## 8. ファイアウォール（ufw）

### 事前確認（ルールの状態把握）

```bash
sudo ufw status verbose
sudo ufw show added
grep IPV6 /etc/default/ufw     # IPV6=yes であること
```

### 設定

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit 22/tcp
```

### 事前確認（enable の前に必ず実施）

```bash
sudo ufw show added
```

**期待する出力**：自分が追加したルール（`limit 22/tcp`）のみが表示されること。

**補足**：イメージによっては "OpenSSH" というプロファイルのALLOWルールが最初から登録されている場合がある（このALLOWルールがいつから存在したかは確認できていない）。ufwのルールは上から順に評価され最初に一致したもので確定するため、ALLOWがLIMITより前にあるとレート制限が黙って無効化される。

`sudo ufw show added` の出力にALLOWのSSH関連ルールが含まれていた場合は、次で削除してから `enable` する。

```bash
sudo ufw delete allow OpenSSH     # v4/v6 の両方が削除される
```

**再確認**：

```bash
sudo ufw status verbose
```

ALLOWの行が無いことを確認してから、次に進む。

```bash
sudo ufw enable
```

**期待する最終状態**：

```
22/tcp        LIMIT IN    Anywhere
22/tcp (v6)   LIMIT IN    Anywhere (v6)
```

※ ALLOWの行が存在しないこと。

【注記（2026-10-24）】これは8節の時点の最終状態である。その後、12節で80番、36節で443番を足している。今の規則は `sudo ufw status verbose` で見る

### 判断の理由

- incoming を既定で拒否し、通すものだけを明示する
- `allow` ではなく `limit` を使う（同一IPから30秒に6回以上の接続をブロック）。fail2banを導入しない代わりの、ufw標準機能によるレート制限
- SSHポートは22のまま変更しない。ConoHaのコントロールパネルは任意ポートを指定できないため、ポートを変更するとConoHa側の層を「全て許可」にせざるを得ず、多層防御の外層を失う。ポート変更で得られるのはログのノイズ削減という副次的な利益にとどまるため、天秤が合わない
  - 【注記（2026-10-24）】ConoHa のコントロールパネルの仕様は、2026-08-19 の時点の記載である

### 外部からの検証

```bash
ssh <USER>@<SERVER_IP>              # → 接続できること
nc -zv -w 5 <SERVER_IP> 80          # → タイムアウトすること
```

※ "Connection refused" ではなくタイムアウトになるのが正しい。refusedは「届いたうえで拒否」、タイムアウトは「そもそも届いていない」。

**注意**：ポートを開けるときはConoHaのセキュリティグループとufwの2箇所を確認する必要がある。

### fail2ban が動いていた（2026-10-21）

上の判断の理由は fail2ban を導入しないと書いているが、本番では fail2ban が動いていた。

**実測（2026-10-21）**

- apt の記録（`/var/log/apt/history.log*`）に、fail2ban を入れた記録は無い
- `/etc/fail2ban/` と、その中の `jail.local`・`paths-overrides.local` の日付は、2026-06-05 07:12〜13 である
- `jail.local`：`[sshd]` に `enabled = true`、`bantime = 86400`、`findtime = 600`、`maxretry = 5`。`paths-overrides.local`：`[DEFAULT]` に `sshd_backend = systemd`
- `fail2ban-client status` が示す見張りは `sshd` の1つだけである
- ufw の 22/tcp は、IPv4・IPv6 とも `LIMIT IN` のままである

**推測**：ConoHa の初期のイメージに、設定つきで最初から入っていた。根拠は、apt の記録に入れた記録が無いことと、設定ファイルの日付である。サーバーを作った日はこの手順書に書かれておらず、日付とは照らせていない。4節の初期状態の確認は、fail2ban の有無を見ていない。

**判断（2026-10-21）：残す。** 理由：意図して入れたものではないが、あるならメリットがある。黙って落ちても、このプロジェクトへの影響は小さい。修正版が配られる保証が無くても（32節）、影響は限りなく無い（本人の判断、2026-10-21）。メリットの中身は、一般論としては、同じ接続元からのログインの試行の回数を減らせることである。ログインの前に突かれる脆弱性に対して効く。このサーバーで確かめたものではない。

**今の SSH の守り**は、次が重なっている。

- 鍵だけの認証（7節）
- `AllowUsers`（7節）
- ufw の `limit`（この節）
- fail2ban（上の設定。`sshd` の見張りだけ）

**自分が遮断されたとき**：上の設定では、SSH の認証に10分で5回失敗すると、その接続元が1日遮断される（設定値から読んだもの。遮断が起きるところは確かめていない）。遮断されたら、ConoHa のコンソール（3節）から入って復旧する。

**再検討の条件**

- fail2ban の脆弱性が、月次の点検（40節）で見つかったとき。代わりの手段は、止める・消すこと（32節）
- 自分が遮断されることが起きたとき

---

## 9. 自動セキュリティ更新

### 現状確認

```bash
systemctl status unattended-upgrades --no-pager
cat /etc/apt/apt.conf.d/20auto-upgrades
grep -vE '^\s*(//|$)' /etc/apt/apt.conf.d/50unattended-upgrades
```

**記載すべき事実**：

- Ubuntu Serverでは `unattended-upgrades` が既定で有効
- `Allowed-Origins` に `-updates` が含まれないため、自動適用されるのは実質セキュリティ更新のみ
- 自動再起動は既定で無効

【注記（2026-10-24）】上の3つは、2026-08-19 の時点の既定の状態である。今の実効値は、下の検証の `apt-config dump` で見る

### 設定

```bash
sudo tee /etc/apt/apt.conf.d/52unattended-upgrades-local > /dev/null <<'EOF'
// 自分の判断による設定はこのファイルに集約する。
// APT の設定は後から読まれた値が勝つため 52-（50- より後）とする。

Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "19:00";
Unattended-Upgrade::Automatic-Reboot-WithUsers "true";
EOF
```

【写し（2026-10-24 に注記）】このブロックの `52unattended-upgrades-local` は、本番に書いた内容の写しで、正は本番にある。突き合わせるときは、`cat /etc/apt/apt.conf.d/52unattended-upgrades-local` の出力とこのブロックを全文で比べる

### 判断の理由

- 自動再起動を有効にする理由：「気づいたら手動で再起動する」運用は続かない。忘れた分だけカーネルの脆弱性が放置される
- 19:00 UTC を選ぶ理由：日本の午前4時（閲覧者が最も少ない）かつ運用者のタイムゾーン（UTC+7）の午前2時（運用者が作業していない）
- 自動適用の範囲はセキュリティ更新のみに留める（既定のまま）。通常更新まで自動化すると機能変更が予期せず入る

### 検証

```bash
apt-config dump | grep -i "unattended-upgrade::automatic"
sudo unattended-upgrade --dry-run --debug
```

### 修正版が自動で入るまでの遅れ（2026-10-22）

自動で入る範囲（どの置き場所の更新か）と、いつ入るかは別である。

**実測（2026-10-22、時刻は UTC）**：PHP の Critical の脆弱性の告知（Ubuntu の USN-8948-1、2026-10-21。26.04 の修正版は `8.5.4-0ubuntu1.5`）の後、本番の `php8.5-fpm`・`php8.5-cli` はまだ修正の前の `8.5.4-0ubuntu1.4` だった。

- 自動更新の記録で、最後に PHP を更新したのは 2026-10-20 06:50（`1.4` への更新）
- 2026-10-21 06:19 の実行は完了していた。同日 12:14 の実行は、開始の記録だけがあった
- 2026-10-22 06:33 の実行は `ca-certificates`・`liblzma5`・`xz-utils` を入れたが、PHP の `1.5` は入れなかった
- `apt-daily.timer`（一覧の取り直し）の前回は、確認の約9時間前だった。`apt-daily-upgrade.timer`（入れる作業）の前回は 06:33 ごろで、次回は約21時間後だった
- 手で一覧を取り直すと、`-security` にもある更新（`distro-info-data`・`libnss3`）が見えた

**推測**：一覧の取り直しと入れる作業は、別の時刻に動く。前の晩に一覧を取り直した時点では `1.5` がまだ置かれておらず、06:33 の自動更新は古い一覧のまま動いた。このため、修正版が置かれてから自動で入るまで、最大で1日半ほどかかりうる。06:33 に `php8.5-fpm` が再起動していたのは、自動更新で入った `liblzma5` を使い直すためだったと読める（40節）。

### Critical の告知に気づいたときの手順

```bash
sudo apt-get update && sudo apt-get install --only-upgrade '<パッケージ>'   # 例：'php8.5-*'
sudo systemctl restart <サービス>                                           # 例：php8.5-fpm
apt-cache policy <パッケージ>                                               # Installed が修正版であること
systemctl status <サービス> --no-pager                                      # 起動時刻が更新の後であること
```

最後に、ブラウザで表示を確かめる。

- `--only-upgrade` は、入っているパッケージだけを上げ、新しいパッケージを入れない
- **パッケージが入れ替わっても、動いているプロセスは再起動まで古いままである。** そのため、該当するサービスを再起動し、起動時刻で確かめる

実測（2026-10-22）：この手順で、入っていた10パッケージ（`php8.5-cli`・`-common`・`-curl`・`-fpm`・`-gd`・`-intl`・`-mbstring`・`-readline`・`-xml`・`-zip`）が `8.5.4-0ubuntu1.5` に上がった。新しく入ったものは0だった。`php8.5-fpm` の起動時刻は 08:19:14 になり、ブラウザでの表示も問題なかった。

### 判断（2026-10-22）：遅れは受け入れ、気づいたら手で入れる

自動更新の遅れは受け入れる。Critical の告知に気づいたら、上の手順で手で入れる（本人の判断、2026-10-22）。

理由：今回も、人が報道に気づいて対応が始まった。人が気づく経路は働いている。また、ポートフォリオの運用の方針（32節）からは、仕組みを増やすより手順を記録するほうが見合う。

**再検討の条件**：このサーバーで他のプロジェクトを動かすなど、使い方が変わったとき。そのときは、次の2つの案を検討する。

- 自動更新の回数を増やす
- 告知を購読する

気づく経路：人が気づく。

【注記（2026-11-03）】7-9f で、告知を購読する案（Ubuntu のセキュリティの告知のメーリングリストや RSS。https://ubuntu.com/security/notices 、2026-11-03 に確かめた）を改めて見送った。人の理由：量が多すぎて、読まなくなる。上の判断と再検討の条件は変わらない（台帳 41-7）

---

## 10. タイムゾーンとホスト名

```bash
sudo timedatectl set-timezone UTC

OLD_HOSTNAME=$(hostname)
sudo hostnamectl set-hostname portfolio
sudo sed -i "s/${OLD_HOSTNAME}/portfolio/g" /etc/hosts
cat /etc/hosts

sudo tee /etc/cloud/cloud.cfg.d/99-preserve-hostname.cfg > /dev/null <<'EOF'
preserve_hostname: true
EOF
```

【写し（2026-10-24 に注記）】このブロックで書いた `/etc/hosts` の書き換えと `99-preserve-hostname.cfg` は、本番の内容の写しで、正は本番にある。突き合わせるときは、`cat /etc/hosts` と `cat /etc/cloud/cloud.cfg.d/99-preserve-hostname.cfg` の出力と比べる

### 判断の理由

- UTC にする理由：運用者のタイムゾーン（UTC+7）とConoHa初期設定（UTC+9）がずれており、どちらに寄せても変換が必要になる。UTCという中立の基準にすれば、どこから見ても変換ルールが一定になる
- `/etc/hosts` も更新する理由：ホスト名の名前解決に失敗すると `sudo` の実行が数秒待たされる（原因が分かりにくい詰まり方）
- 変更前のホスト名を `OLD_HOSTNAME` に取ってから `hostnamectl set-hostname` する理由：変更前のホスト名はインスタンス固有の自動採番値であり、固定値でもプレースホルダでも書けない。**先に取得してから変更する順序**でなければ、`sed` の置換対象が失われる
- `preserve_hostname` を明示する理由：cloud-initの既定は `false` で、再起動時にホスト名をmetadataの値へ戻す可能性がある

### 【設定ファイルの優先順位について注意】

| 対象 | 優先されるほう |
|---|---|
| sshd | 先に読まれた値が勝つ |
| APT | 後に読まれた値が勝つ |
| cloud-init | 後に読まれた値が勝つ |

「番号が大きいほうが強い」と一律に覚えると間違える。ソフトウェアごとに確認すること。

### 検証

```bash
sudo systemctl reboot
# 再接続後
hostname
timedatectl
sudo ufw status verbose
```

再起動を跨いで設定が維持されることを確認する。

---

## 11. 接続の簡略化（作業端末側）

**目的**：毎回 `ssh -i ~/.ssh/<KEY_NAME> <USER>@<SERVER_IP>` と打たなくて済むようにする。

`~/.ssh/config` に `Host` エントリを追加し、`chmod 600` する。以降は `ssh <ホスト別名>` だけで接続できる。

### SSH接続の維持（ServerAliveInterval）

SSH接続が無操作で切断される問題への対処として、`~/.ssh/config` に以下を追加した。

```
ServerAliveInterval 60
ServerAliveCountMax 3
```

【写し（2026-10-24 に注記）】作業端末の設定の写しで、正は作業端末の `~/.ssh/config` にある

**理由**：作業中に切断されると、設定変更時に「既存の接続を命綱として保つ」手順が成立しなくなるため。60秒ごとに信号を送って接続を維持する。

---

## 12. Nginx のインストール

**目的**：Webサーバーを導入し、外部からHTTP経由で疎通できる状態を作る。

```bash
sudo apt update
sudo apt install -y nginx
systemctl status nginx --no-pager
systemctl is-enabled nginx
```

**期待する出力**：

- `Active: active (running)`
- `is-enabled` が `enabled`

### 判断の理由

- `is-enabled` の確認が重要な理由：自動セキュリティ更新（9節）で深夜に再起動する設定にしているため、自動起動が無効だと再起動後にサイトが落ちたままになる

### ufw への80番の追加

ConoHaのセキュリティグループは `IPv4v6-Web` で既に許可済みのため、この作業はufw側のみである。

```bash
sudo ufw allow 80/tcp
sudo ufw status verbose
```

**期待する出力**：`80/tcp` がIPv4とIPv6の両方に `ALLOW IN` として表示され、`22/tcp` は `LIMIT` のままであること。

### 検証

ブラウザで `http://<SERVER_IP>` を開き、"Welcome to nginx!" が表示されることを確認する。

この表示は、ConoHaセキュリティグループ → ufw → Nginx の3層がすべて通って初めて成立する。

---

## 13. PHP 8.5 と PHP-FPM のインストール

### 必要な拡張の特定（推測せず composer.json から逆算する）

composer.json に `ext-*` の明示的な記載はないため、パッケージから逆算した。

- `intervention/image` → GD または Imagick
- `league/commonmark` → mbstring
- `laravel/framework` → ctype / curl / dom / fileinfo / filter / hash / mbstring / openssl / pcre / pdo / session / tokenizer / xml
- `spatie/laravel-image-optimizer` → 外部のCLIツール（後述の判断2を参照）

### 判断1：Imagick ではなくGDを使う

`intervention/image` はどちらでも動くが、ImageMagickは依存が重く、過去に脆弱性の報告が多い。このサイトが必要とする処理にはGDで足りる。

### 判断2：画像最適化の外部ツール（jpegoptim / pngquant 等）は入れない

`spatie/laravel-image-optimizer` は、PHPの拡張ではなくサーバーにインストールされたコマンドを呼び出して動く。

しかし `OptimizeImages` コマンド（`images:optimize`）は開発環境で手動で実行し、生成されたwebpファイルはgitにコミットされ、デプロイ時点で揃っている。サーバーの役割は「置く」と「返す」であって「作る」ではない。

副次的な利益として、インストールするソフトウェアが減れば攻撃面が減り、更新対象も減る。

※ パッケージ自体は `composer install` で本番にも入るが、実行しないため害はない。

※ 画像を差し替えるときの名前の付け方は、40節に置く。

【訂正（7-7a）】当初この判断は、このコマンドを開発環境のプレコミットで実行すると記載していたが、誤りである。手順書を実物に合わせ、手動で実行する形を正とする。プレコミットには入れない。

- 実測（2026-10-11）：プレコミットのフック、lint-staged の設定、`package.json` に、`images:optimize` が入ったことは一度も無い。`git log -p --all -- .husky/pre-commit lint-staged.config.js package.json` の出力に該当が無く、`git log --oneline --all -S 'images:optimize' -- .husky lint-staged.config.js package.json` も0件だった
- 再検討の条件：変換を忘れたことで、本番の表示が壊れたとき
- 気づく経路：作品の画像（`thumbnail`・`gallery`・`ogImage`）とアバターは、CI のコンテンツの検証（`scripts/validate-content.ts`）が実ファイルの有無を検査する。`thumbnail` と `gallery` は webp を指すため、変換の実行忘れにも気づける（7-7b）。OGP 既定画像は CI のテスト（`PageMetaTest`）が検査する

### 判断3：`php8.5-intl` は入れない

composer.json から要求されておらず、必要になれば後から追加できる。推測で先回りすると、後から棚卸ししたときに「なぜ入っているか」が説明できなくなる。必要ならインストール時か実行時に明確なエラーが出る。

【後日の訂正】この判断の後、Composerをaptで導入した際にphp8.5-intlが依存関係として自動的に導入された。

害はないが、「入れない」と記録した文書と実態が食い違うことになった。

教訓：「入れない」という判断は、自分が明示的に入れない場合にのみ成立する。依存関係として引き込まれる経路は判断の外にある。「入れない」と決めたものは、後で実際に入っていないかを確認する必要がある。

### パッケージ名の確認（推測せず実測する）

```bash
apt-cache search "^php8\.5-" | sort
```

存在しないパッケージ名を含めて `apt install` すると、コマンド全体が失敗するため、事前に名前を確認する。

### インストール

```bash
sudo apt install -y php8.5-fpm php8.5-cli php8.5-mbstring \
     php8.5-xml php8.5-curl php8.5-gd php8.5-zip
```

**注意**：`libapache2-mod-php8.5` は入れない。また `php` というメタパッケージを指定するとApacheが一緒に入ることがあるため、必ずバージョンと役割を明示したパッケージ名を使う。

### 確認

```bash
php -v
php -m
systemctl status php8.5-fpm --no-pager
systemctl is-enabled php8.5-fpm
```

**期待する出力**：

- PHP 8.5.x
- gd / mbstring / curl / dom / SimpleXML / zip が含まれる
- FPMが `active (running)` かつ `enabled`

**注意**：`php -v` と `php -m` はCLI側の情報である。PHPはCLIとFPMで別々の設定を持つため、FPM側の状態はphpinfo()をブラウザから確認する必要がある（OPcacheはCLIでは既定で無効）。

---

## 14. Nginx と PHP-FPM の連携

### 前提の確認

```bash
ls -la /etc/nginx/snippets/     # fastcgi-php.conf が存在すること
ls -la /run/php/                # php-fpm.sock が存在すること
```

`fastcgi-php.conf` は、NginxがPHP-FPMにリクエストを渡すときの共通設定をまとめたもの。自分で書くと漏れが出るため、ディストリビューションが用意したものを使う。

### ソケットの構造と注意点

```
php-fpm.sock -> /etc/alternatives/php-fpm.sock -> php8.5-fpm.sock
```

`php-fpm.sock` はalternatives機構を経由したシンボリックリンクである。

- `/run/php/php-fpm.sock` を設定に書く：PHPをアップグレードしても設定変更が不要。ただしどのバージョンに繋がっているかが間接的になる
- `/run/php/php8.5-fpm.sock` を書く：明示的だが、バージョンを上げると設定も変える必要がある

前者を採用した。ただしPHPをアップグレードする際は、この参照先が意図したバージョンを指しているか必ず確認すること。

なお実体のソケットは `srw-rw---- www-data:www-data` であり、www-data以外は読み書きできない。これも内部の防御層の一つになっている。

【注記（2026-10-24）】このソケットの権限は、2026-08-20 の時点の記載である

### 通信方法の判断：Unixソケット（TCPではなく）

- 同一マシン内の通信なので速い（TCPのオーバーヘッドがない）
- 外部から到達できない。ファイルシステム上の存在であり、ネットワーク越しには触れない。TCPだとローカルポートが開く
- 既定に従う（PHP-FPMの初期設定がUnixソケット）

TCPが必要になるのはPHP-FPMを別サーバーに分離する場合だが、その予定はない。

### 【落とし穴】既定のサイト設定ファイルの構造

`/etc/nginx/sites-available/default` は、先頭にコメントアウトされた設定例が置かれており、有効な `server` ブロックはその下にある。

エディタで開いて最初の1画面だけを見ると「全体がコメントアウトされている」と誤認する。

有効な行だけを確認するには次を使う：

```bash
grep -vE '^\s*(#|$)' /etc/nginx/sites-available/default
```

構成全体の把握には次を使う：

```bash
ls -la /etc/nginx/sites-enabled/
ls -la /etc/nginx/conf.d/
grep -nE "include|server \{|root|listen" /etc/nginx/nginx.conf
```

「見た範囲」と「全体」は別物である。

### 設定の追加

バックアップを取ってから、ファイルを書き換える。

```bash
sudo cp /etc/nginx/sites-available/default \
        /etc/nginx/sites-available/default.bak

sudo tee /etc/nginx/sites-available/default > /dev/null <<'EOF'
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    root /var/www/html;
    index index.php index.html index.htm index.nginx-debian.html;

    server_name _;

    location / {
        try_files $uri $uri/ =404;
    }

    # .php で終わるリクエストを PHP-FPM に渡す
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php-fpm.sock;
    }
}
EOF
```

【写し（2026-10-24 に注記）】14節の時点で書いた暫定の内容である。この内容は、25節で配布元の内容に戻した。本番の `default` は、この写しと一致しない

`index` に `index.php` を先頭で追加している。これがないと、ディレクトリにアクセスしたときにPHPファイルが選ばれない。

※ この設定は連携確認のための暫定である。アプリ用の `server` ブロックは、配置場所が決まる7-3cで作成し、そのときこの `default` は無効化する。

【注記（2026-10-24）】これは済んだ。25節でアプリ用のブロックを作り、`default` を無効化して、配布元の内容に戻した

### 検証

```bash
sudo nginx -t
sudo systemctl reload nginx
```

`nginx -t` が `syntax is ok` と `test is successful` を返すことを確認してから `reload` する。エラーが出たら `reload` しない。

ブラウザ確認用に一時ファイルを置く。

```bash
echo '<?php phpinfo();' | sudo tee /var/www/html/info.php > /dev/null
```

`http://<SERVER_IP>/info.php` を開き、以下を確認する。

- PHP Version が 8.5.x であること
- Server API が `FPM/FastCGI` であること（CLIではないこと）→ これがNginxとPHP-FPMが連携している証拠
- Zend OPcacheのセクションが存在し、Opcode Cachingが `Up and Running`
- gd / mbstring / curl / dom / zip の各セクションが存在する

【重要】phpinfo() はサーバーの構成情報をすべて公開する。PHPのバージョン、拡張、ファイルパス、環境変数が誰にでも見える。確認後は必ず削除すること。

```bash
sudo rm /var/www/html/info.php
```

削除後、ブラウザで404になることを確認する。「消したつもり」ではなく「消えたことを外から確認する」。

---

## 15. 実行ユーザーとファイル所有権の設計

※ 実際の適用は7-3c（アプリ配置時）に行う。ここでは設計の記録のみ。

【注記（2026-10-24）】適用は済んだ（下の見出しの「7-3cで適用する設計」も同じ）。適用した手順は22節にある

### プロセスの実行権限

| プロセス | 権限 |
|---|---|
| Nginx master | root（80番ポートを開くために必要） |
| Nginx worker | www-data |
| PHP-FPM master | root |
| PHP-FPM pool www | www-data |

Webサーバーは外部からの入力を受け取る最前線である。脆弱性を突かれたとき、rootで動いていればその瞬間にサーバー全体を掌握される。権限を限定したユーザーで動かせば、被害はその権限の範囲に留まる。

### ファイルの所有権（7-3cで適用する設計）

- 所有者：`<USER>`（デプロイする人）
- グループ：www-data
- `storage/` と `bootstrap/cache/` のみグループ書き込みを許可
- それ以外のコードはwww-dataから読み取りのみ

【注記（2026-10-24）】`bootstrap/cache/` のグループ書き込みは、その後に締めた（29節）。29節には、2026-09-04 の実測で、グループが書けない状態だった記録がある

これにより、`<USER>` はgit pullでき、www-dataは必要な場所にだけ書ける。

【注記（2026-10-24）】サーバー上で手作業の `git pull` はしない。更新は `bin/deploy.sh` が `git fetch` と `git merge --ff-only` で行う（30節）

### PHP-FPMを`<USER>`権限で動かさない理由

「`<USER>`権限で動かす」とは、そのプロセスに`<USER>`の権限を与えること。乗っ取られれば、攻撃者は`<USER>`の権限をそのまま手に入れる。

- コードベース全体への書き込みが可能になる
- `~/.ssh/authorized_keys` に自分の公開鍵を追加でき、以後SSHで入れる
- `~/.bashrc` を書き換え、`sudo` を偽コマンドに差し替えてパスワードを盗める
- sudoグループに所属しているため、パスワードが取れればroot

最前線のプロセスには、できるだけ何も持たせないのが原則である。www-dataはログインシェルもホームディレクトリの実体も持たない。

### 残るリスクと7-3cでの対処

`bootstrap/cache/config.php` はLaravelが起動時に読み込むPHPファイルである。ここに書き込めるということは、実質的に任意のコードを実行させられる。

対処：デプロイ時に`<USER>`が `php artisan config:cache` を実行してキャッシュを生成し、www-dataには読み取り権限だけを与える。実行時にPHPが書き込む必要がなくなる。

`storage/` は書き込みが必須なので残るが、ログとキャッシュのディレクトリであり、PHPとして実行されるファイルではない。

- **メール送信のAPIキー。** `bootstrap/cache/config.php`にAPIキーが平文で入っており、www-dataが読める（実測 2026-09-23：このファイルは640でグループがwww-data）。**www-dataを取られた場合、このドメインの名前でDKIM署名付きのメールを送れる。** キーは差し替えられるが、**送られたメールは回収できない。** この露出は設定の誤りではなく構造である——秘密情報を使う主体が読めなければ使えないため、`storage/`について同じ理由で残ると述べたのと同じ形である。緩和は、キーの権限を送信のみに絞り、送信元ドメインを1つに限定することである（19節）。**ただし実測（2026-09-23）：全権限のキーには送信元ドメインを限定する仕組みが無い。同じアカウントに全権限のキーが1本でもあると、この緩和は効かない**（7-10）

---

## 16. 本番向け PHP 設定の確認と調整

### 現状の確認方法

php.iniは2000行近くあり目で追えないため、有効な行だけを抽出する。

```bash
grep -vE '^\s*(;|$)' /etc/php/8.5/fpm/php.ini | grep -iE "display_errors|display_startup_errors|expose_php|memory_limit|max_execution_time|post_max_size|upload_max_filesize|disable_functions|open_basedir|error_reporting|log_errors"
```

### 確認結果：Ubuntuのfpm/php.iniは既に本番向けだった

| 項目 | 値 | 評価 |
|---|---|---|
| display_errors | Off | エラー内容がブラウザに出ない |
| display_startup_errors | Off | 同上 |
| expose_php | Off | X-Powered-By でバージョンを公開しない |
| log_errors | On | エラーはログに残る |
| error_reporting | E_ALL & ~E_DEPRECATED | 妥当 |
| memory_limit | 128M | 通常のWebリクエストには十分 |
| max_execution_time | 30 | 妥当 |
| post_max_size / upload_max_filesize | 8M / 2M | アップロード機能がないため十分 |
| disable_functions | 空 | 未設定（後述の判断で設定する） |
| open_basedir | 未設定 | 意図的に設定しない（後述） |

「本番向けに変更が必要だろう」と想定していたが、実測すると既に適切だった。推測で作業を始めず、まず現状を見ることの実例。

【注記（2026-10-24）】この表は、2026-08-21 の時点の値である（`disable_functions` は、この後にこの節で設定した）

**【注記（7-5c-2）】この値はソケットの応答待ちを中断しない。** 実測（2026-09-27）：`php-fpm8.5 -i`の出力で`Zend Max Execution Timers`が`disabled`だった。この機構が無効な場合、`max_execution_time`はシステムコールの待ち時間を計測に含めない。**したがって外部への接続の応答を待っている間は、この30秒では止まらない。** 実際に効くのは`default_socket_timeout`（実測 2026-09-27：60）である。**CPUを使い続ける処理にはこの30秒が効く。**

**4つのタイムアウトには、意図した順序がある。短い順に、次の4つである。**

```
SMTPの送信      （19節）
max_execution_time（この節）
Nginxの読み取り   （36節）
PHP-FPMの強制終了 （27節）
```

**値はここに書かない。** それぞれの節にある。**この並びは、順序を示すための索引である。**

**この順序にする理由は2つある。**

- **PHPがNginxより先に諦めること。** そうでないとNginxがタイムアウトを返し、アプリケーションが利用者に何も伝えられない。実測（2026-09-27）：SMTPの上限を短くしたことで、送信の失敗のときに利用者へ文面を出せるようになった
- **PHP-FPMがNginxより後に諦めること。** PHPが最後まで走れば、ログを書ける

**したがって、どれか1つの値を変えるときは、4つの順序が崩れないかを確かめること。**

### OPcacheの状態

OPcacheはPHP本体に静的に組み込まれており、共有拡張としてconf.dに登録されてはいない（推測を含む）。fpm/php.iniの`[opcache]`セクションは全行がコメントアウトされているため、すべてPHPの組み込み既定値が効いている。

OPcacheが実際に稼働していることは、14節でphpinfo()により確認済みである（Zend OPcacheのセクションが存在し、Opcode Cachingが`Up and Running`）。

以後、稼働状況とキャッシュの使用量を確認するには、一時的なPHPファイルから次を出力する。

```php
<?php
var_dump(opcache_get_status(false));
```

確認したい項目：

- `opcache_enabled` が`true`であること
- `num_cached_scripts`（キャッシュ済みのファイル数）
- `max_cached_keys` / `opcache.max_accelerated_files`（上限）に達していないこと
- `memory_usage`の`free_memory`が枯渇していないこと

phpinfo() ではなく必要な項目だけを出すこと。確認後は必ずファイルを削除し、404になることを確かめること。

判断：`opcache.validate_timestamps` は既定の`1`のままとする。

- `0` にするとPHPファイルの更新確認がなくなり速くなるが、デプロイのたびにPHP-FPMのreloadが必須になる
- 忘れると「デプロイしたのに反映されない」という原因の分かりにくい事象が起きる
- このサイトのトラフィックでは、更新確認のコストは無視できる
- デプロイを自動化してreloadを手順に組み込めば「忘れる」経路が消えるため、その時点（7-4f）で`0`を再検討する

未実測の項目：`opcache.max_accelerated_files` の既定は10000だが、Laravelはvendorを含めるとファイル数が多く、超える可能性がある。アプリ配置後に`opcache_get_status()`で実測すること。

【7-4f】この実測を行った。下記「再検討（7-4f）」を参照。

### 再検討（7-4f）：`opcache.validate_timestamps` は変えない

7-4e でデプロイが自動化され、上の判断が再検討の条件としていた「reload を手順に組み込める」状態が整ったため、本番サーバーで実測して再検討した。**結果：変えない（既定の`1`のまま）。**

**測定方法**（将来また測るときのために記録する）

- 一時的な PHP ファイルを `public/` に置き、`ini_get('opcache.validate_timestamps')` の値を返させて、PHP-FPM が実際に使っている値を確認した（設定ファイルの記載ではなく実効値を見るため）。
- `curl -u <USER> -s -o /dev/null -w '%{time_total}\n' 'https://new.ikshowcase.site/?n=[1-40]'` でトップページを40回引き、後半20回の平均で比較した。
- 設定の切り替えは `/etc/php/8.5/fpm/conf.d/` に `99-*.ini` を置いて `systemctl reload php8.5-fpm` で行った（副産物：この置き場所で FPM の opcache 設定を変えられることを実測で確認した。次に再検討するとき置き場所を探さずに済む）。
- 測定後、一時ファイルと実験用の `.ini` は削除した。

**実測（2026-09-12）**

| 測定 | 設定 | ワーカーの状態 | 後半20回の平均 |
| --- | --- | --- | --- |
| 1 | `=1` | 長く生きたワーカー | 28.9 ms |
| 2 | `=1` | 長く生きたワーカー | 31.6 ms |
| 3 | `=0` | reload 直後 | 20.6 ms |
| 4 | `=1` | reload 直後 | 22.2 ms |

**読み取り**

- 設定そのものの効果（測定3と4。条件が揃っており違いは設定だけ）は1.6 ms。各回の値は15〜30 msに散らばっており、20回平均の不確かさはおよそ±1 ms。**1.6 msの差はこのばらつきと同じ大きさで、この測定では区別できない。**
- ワーカーの状態による差（測定1・2 対 測定3・4）は約30%。方向は一貫しているが、各条件の観測が2回だけで、しかも古い2回が先・新しい2回が後という時間の並びになっている。外的な要因と区別できていないため、**示唆的だが確定していない。**

**判断（変わらず）**：`opcache.validate_timestamps` は既定の `1` のまま。

- 効果が測定のばらつきに埋もれる。
- 代償は明確に大きい。`0` にすると、デプロイのたびに opcache を明示的にリセットする必要が生じる。素直な方法は php-fpm の reload で、これには管理者権限が要る。**`bin/deploy.sh` に `sudo` が戻ることになる**（30節で `sudo` を使わない設計にしたスクリプト）。避けるにはアプリ側にリセットの経路を作る必要があり、その設計と認証が別途要る。
- `0` にすると「デプロイのたびに reload が必須」という維持依存が1本増える。

**再検討すべき条件**

| 条件 | 何が変わるか |
| --- | --- |
| 応答時間が課題になったとき（トラフィックの増加、ページの重量化など） | 効果の側。現状は20〜30 msで体感に影響しないが、課題になれば数%でも取りに行く価値が出る |
| `sudo` を使わずに opcache をリセットできるようになったとき | 代償の側。代償が消えれば、効果が小さくても採れる |
| 測定の精度を上げられるとき | 根拠の側。今回は測定ごとのばらつきが効果より大きかった。負荷をかけた状態で条件を交互に切り替えて多数回測れば、効果の有無を確定できる |

### 実測（7-4f）：opcache のサイズ設定は十分

`opcache_get_status()` で確認した（2026-09-12）。サイズ設定（`memory_consumption` / `max_accelerated_files`）は変えない。

| 項目 | 値 |
| --- | --- |
| メモリ | 22.2 MB / 128 MB 使用（`memory_consumption` は既定の128） |
| キャッシュ済みスクリプト | 476 / 10000（`max_accelerated_files` は既定） |
| `wasted_memory` | 0.0 MB |
| `oom_restarts` / `hash_restarts` | 0 / 0 |
| hits / misses | 18135 / 477（ヒット率97.4%。missesはほぼ初回コンパイル分） |

この統計は reload の直後に取ったもので、それ以前の状態は失われている。分かるのは「この規模のワークロードに対して設定値が十分かどうか」だけである。

### PHP-FPMのプロセス設定（PHP-FPMを入れた直後の値）

```bash
grep -vE '^\s*(;|$)' /etc/php/8.5/fpm/pool.d/www.conf
ps -o pid,rss,cmd -C php-fpm8.5
free -m
```

PHP-FPM を入れた直後、Laravel アプリを配置する前の値（26節の測定条件を参照）：

```
user = www-data / group = www-data
listen = /run/php/php8.5-fpm.sock
pm = dynamic
pm.max_children = 5
pm.start_servers = 2
pm.min_spare_servers = 1
pm.max_spare_servers = 3
```

このブロックは初期構築時点の記録であり、書き換えていない。初期構築時点の値は、後の調整が「何をどう変えたか」を読むための起点として意味を持つため、そのまま残す。

その後の調整：`pm.max_children` は26節の実測にもとづき27節で `5` → `10` に変更した。`pm.max_requests` は当時未設定だったが、7-4f でこの節内の「判断：`pm.max_requests = 500` を設定する（7-4f）」のとおり `500` を設定した。**現在の値はそれぞれの節を参照すること（重複を避けるため、ここには書かない）。**

アイドル時のメモリ：master 約35MB、poolプロセス各約13MB
サーバー全体：Mem 1961MB（うちavailable 1562MB）、Swap 2047MB

【メモリ設計の方針】

`pm.max_children` は、swapに依存しない前提で決める。

swapはディスク上の領域であり、実メモリより桁違いに遅い。常時稼働するPHP-FPMがswapに落ちると、レスポンスが恒常的に悪化する。swapは「落ちないための保険」であって「使う前提の容量」ではない。

したがって、次の式が実メモリの安全な範囲に収まるように決める。

```
pm.max_children × 1プロセスあたりの実使用量
```

一方、Viteのビルドのような一度きりの処理では、swapを保険として当てにしてよい。遅くても完了することが優先されるためである。

```
常時稼働するもの（PHP-FPM）  → swap に依存しない
一度きりの処理（ビルド）      → swap を保険として使ってよい
```

【注記（2026-10-24）】7-4e から、サーバーではビルドしない（21節）。上のビルドの行は、サーバーでビルドしていた頃の方針である

`pm.max_children` の調整は、アプリを動かしてから実測して行う。アイドル時の値では1リクエストあたりの実使用量が分からないため。

【注記（2026-10-24）】この実測と調整は済んだ（26節・27節）

【注意】poolの`listen`は`/run/php/php8.5-fpm.sock`（バージョン固定）だが、Nginxの`fastcgi_pass`は`/run/php/php-fpm.sock`（alternatives経由）である。実体は同じだが参照の仕方が異なる。PHPをアップグレードする際は両方を確認すること。

### 判断：`pm.max_requests = 500` を設定する（7-4f）

`/etc/php/8.5/fpm/pool.d/www.conf` の該当行（設定ファイル自身が例として示していた値）のコメントを外し、`pm.max_requests = 500` にした。処理したリクエスト数がこの値に達したワーカーは、次のリクエストの後に作り直される。

設定前は未設定（既定値 `0` ＝無制限）で、php-fpm を起動してから一度もワーカーが作り直されていなかった。

**確認**

- `sudo php-fpm8.5 -t` → `test is successful`
- `sudo systemctl reload php8.5-fpm` → `active`
- `sudo php-fpm8.5 -tt` → `NOTICE: pm.max_requests = 500`（実効値として確認）

**判断の理由**

- 上の「再検討（7-4f）：`opcache.validate_timestamps` は変えない」の測定で、「長く生きたワーカーの方が遅い」という観測があった。**ただし原因は特定できておらず、再現も確認していない。**
- 代償がほぼゼロ。設定1行で、opcache は共有メモリ上にありワーカーを作り直しても消えないため、デプロイ手順も変わらず、維持依存も増えない。

**証拠の強さの使い分け**：上の `opcache.validate_timestamps` は代償が明確に大きいため、効果を確かめてから採る方針にした（不確かな効果では採らなかった）。この `pm.max_requests` は代償がほぼゼロなので、効果がまだ不確かな観測（ワーカー劣化の約30%差）だけを根拠に採用した。**代償の大きさに応じて、要求する証拠の強さを変えている。**

**限界**：観測された劣化が時間経過によるものなら、リクエスト数で数える `pm.max_requests` では防げない。現在のサイトは訪問がほとんど無く、500 に達するまで相当かかる。**7-9（公開後）に再測定すべき項目。**

【注記（2026-11-01）】7-9d で、再測定しないと決めた（人）。「効果なし」と出ても、`500` を変えて得るものが無い。代償がほぼゼロのため設定したもので、測った結果で判断が変わらない。**再検討の条件：PHP-FPM に関わる障害や、応答が遅くなる・メモリが増えるといった不具合が出たとき**（台帳 41-9）

### 判断：disable_functionsを設定する

```bash
sudo tee /etc/php/8.5/fpm/conf.d/99-hardening.ini > /dev/null <<'EOF'
; PHP-FPM の堅牢化
; 自分の判断による設定はこのファイルに集約する。
; conf.d は php.ini の後に読まれ、後の値が勝つ。
; fpm/conf.d に置いているため、CLI（php artisan / composer）には影響しない。

disable_functions = exec,passthru,shell_exec,system,proc_open,popen,pcntl_exec,dl
EOF
```

【写し（2026-10-24 に注記）】このブロックの `99-hardening.ini` は、本番に書いた内容の写しで、正は本番にある。突き合わせるときは、`cat /etc/php/8.5/fpm/conf.d/99-hardening.ini` の出力とこのブロックを全文で比べる。効いている値は、下の検証の方法で見る

【注記（2026-10-27）】このファイルには、2026-10-27 に3行を足した。今の全文の写しは、下の「判断：`session.upload_progress.enabled` を 0 にする（2026-10-27）」にある。突き合わせは、そちらの写しで行う

理由：

- Webリクエストから OS コマンドを実行できないようにする。攻撃者がPHPコードを実行できる状態になっても、できることが大きく狭まる
- このサイトはWebリクエスト中に外部コマンドを呼ばない（画像最適化は開発環境でのみ実行する）
- fpm/conf.dに置くためCLIには影響しない。「Webからはコマンドを実行できないが、デプロイ作業は普通にできる」状態になる

【影響範囲】

| 対象 | 影響 | 根拠 |
|---|---|---|
| queue:work のシグナル制御 | 影響なし | CLIはcli/php.iniを読む。本設定はfpm/conf.dにあるため届かない |
| php artisan / composer | 影響なし | 同上 |
| pcntl_exec | 対象が存在しない | pcntl拡張を導入していない。将来導入した場合の保険として列挙している |
| Webリクエスト中のProcessファサード等 | 未検証 | 本サイトでは使用していないと考えているが未確認。アプリ配置後に全ページを動かして確認すること |
| MAIL_MAILER=sendmail | 使用できない | proc_openを使うため |

【注記（2026-10-24）】アプリのコード（`app/`・`routes/`・`bootstrap/`・`config/`）に、外部のコマンドを呼ぶ使い方は無い（2026-10-24、`git grep`）。全ページを動かして確かめた記録は無い

この設定の要は「CLIには一切影響しない」ことである。fpm/conf.dに置いているため、Webからはコマンドを実行できないが、デプロイ作業（artisan / composer）は通常どおり行える。

【7-5への影響】`proc_open` を無効化したため、`MAIL_MAILER=sendmail` は使えない。Resendは SMTP または HTTP API を使うため問題ないが、送信方式を決める際の制約になる。**実測（2026-09-25）：`vendor/symfony/mailer`の`sendmail`のトランスポートが、外部プロセスを起動して`proc_open`を呼んでいることを、コードを読んで確認した。**

**【追記（7-5b）】メール送信に使う関数が無効化されていないことを確認した。**

実測（2026-09-25）：`php-fpm8.5 -i`が出力する実効値は`exec,passthru,shell_exec,system,proc_open,popen,pcntl_exec,dl`の8件で、ローカル値とマスター値は一致していた。同日、`/etc/php/8.5/fpm/pool.d/`にこの設定を上書きする記述が無いことも確認した。**SMTPでの送信が使う`stream_socket_client`・`stream_socket_enable_crypto`・`fsockopen`および読み書きの関数は、いずれも無効化されていない。**

**この確認はコマンドの出力によるものであり、FPM経由で実際に1通送った結果ではない。** 実際の送信による確認は7-5cで行う。

【注記（2026-10-24）】実際の送信は、その後に本番で確かめた（19節。2026-09-29）

### 判断：`session.upload_progress.enabled` を 0 にする（2026-10-27）

CVE-2026-115560（セッションのアップロードの進み具合を使う、リモートからのコードの実行）への備えとして、PHP-FPM で `session.upload_progress.enabled` を `0` にした（本人の判断、2026-10-27）。

- PHP の公式は、2026-10-23 の告知で、次の定例のリリースまでこの値を `0` にすることを勧めた。修正版はまだ無い（出典：PHP の公式のお知らせ、2026-10-23。https://www.php.net/ ）
- 起きる条件は3つ（`session.serialize_handler` を `php_binary`・`php_serialize` にしている／`session_start()` の前に `ini_set()` で `php` に切り替える／この機能が有効）。このサイトは、前の2つに当てはまらない（Laravel は PHP 組み込みのセッションを使わない）。それでも止めるのは、このサイトにアップロードの機能が無く、止めても失うものが無いため
- **修正版が出た後も戻さない。** 戻しても得るものが無い
- **再検討の条件：アップロードの機能を足すとき。** 気づく経路：その機能を作る作業の中で人が気づく
- 置き場所は、自分の判断による設定を集めた `99-hardening.ini`（上の「判断：disable_functionsを設定する」）。fpm/conf.d に置いているので、CLI には影響しない。開発環境のコンテナには入れていない（`docs/environment.md` の「揃えない差」）。修正版を入れる手順は9節、台帳 41-6

【追記（2026-12-17）】修正版が入った。Ubuntu の修正版（`php8.5-fpm` 8.5.4-0ubuntu1.8）が入り、changelog に CVE-2026-115560 の行があることを確かめた。PHP-FPM は更新と再起動で新しい版で動いている。開発環境も同じビルドに揃った（2026-12-17、月次の点検）。上の判断のとおり、`session.upload_progress.enabled = 0` は戻さない。このサイトが使わない機能のため。再検討の条件（アップロードの機能を足すとき）は、そのまま残す。上の「修正版はまだ無い」は、2026-10-27 の時点の記載である。台帳の行は 41-6 から 41-9 へ移した

足した3行：

```bash
sudo tee -a /etc/php/8.5/fpm/conf.d/99-hardening.ini > /dev/null <<'EOF'

; CVE-2026-115560 への備え（2026-10-27）。アップロードの機能が無いので止める。
; 修正版が出た後も戻さない。再検討の条件：アップロードの機能を足すとき（16節）
session.upload_progress.enabled = 0
EOF
sudo php-fpm8.5 -t
sudo systemctl restart php8.5-fpm
```

【写し（2026-10-27）】足した後の `99-hardening.ini` の全文。本番に書いた内容の写しで、正は本番にある。突き合わせるときは、`cat /etc/php/8.5/fpm/conf.d/99-hardening.ini` の出力とこのブロックを全文で比べる。

```ini
; PHP-FPM の堅牢化
; 自分の判断による設定はこのファイルに集約する。
; conf.d は php.ini の後に読まれ、後の値が勝つ。
; fpm/conf.d に置いているため、CLI（php artisan / composer）には影響しない。

disable_functions = exec,passthru,shell_exec,system,proc_open,popen,pcntl_exec,dl

; CVE-2026-115560 への備え（2026-10-27）。アップロードの機能が無いので止める。
; 修正版が出た後も戻さない。再検討の条件：アップロードの機能を足すとき（16節）
session.upload_progress.enabled = 0
```

**実測（2026-10-27、時刻は UTC）**

- 変える前：`99-hardening.ini` の中身は、上の 2026-10-24 の写しと同じだった。`php-fpm8.5 -i` で `session.upload_progress.enabled => On => On`。`/etc/php/8.5/fpm/` の中に、ほかにこの値を決めている行は無かった（`grep -rnE '^\s*(php_(admin_)?(value|flag)\[)?session\.upload_progress' /etc/php/8.5/fpm/` の出力なし）
- 足した後：`php-fpm8.5 -t` は `test is successful`。`php-fpm8.5 -i` で `session.upload_progress.enabled => Off => Off`
- 再起動：`systemctl restart php8.5-fpm` の後、`active`。`ActiveEnterTimestamp=Tue 2026-10-27 07:33:18 UTC`
- 動いているワーカーの値：`'0'`。一時的な PHP ファイルを `public/` に置いて `ini_get()` を返させ、すぐに消した。消した後は `404`、`git status` は出力なしだった
- ブラウザで、トップ・作品詳細・About の表示と、問い合わせの送信とメールの受信を確かめた
- その日の Laravel のログのファイルは無かった（その日にまだ記録が無い）

**ワーカーの値の確かめ方**（付録D の「PHP（実行中のプロセス）」。一時的なファイルは、作成・実行・削除を一続きで行う）：`php-fpm8.5 -i` が見せるのは、新しく起動するプロセスが読む設定である。動いているワーカーが同じ値を使っているかは、ワーカーに `ini_get()` を返させて見る。`user=` の行だけを自分の値に書き換えて打つ（上の「この文書の約束」の、動かすコマンドに伏せ字を入れない）。

```bash
user='<ここに作業用ユーザー名>'
cd /var/www/portfolio/public \
  && f="check-$(openssl rand -hex 8).php" \
  && printf '%s\n' '<?php var_export(ini_get("session.upload_progress.enabled"));' > "$f" \
  && curl -s -u "$user" "https://new.ikshowcase.site/$f"; echo
rm -f "/var/www/portfolio/public/$f"
curl -s -o /dev/null -w '%{http_code}\n' -u "$user" "https://new.ikshowcase.site/$f"
git -C /var/www/portfolio status --short
```

期待：1つめの `curl` が `'0'`、2つめが `404`、`git status` は出力なし。`curl -u` はパスワードを対話で尋ね、画面には出さない。

### 判断：php-fpm の umask を 0007 にする

php-fpm が実行時に作るファイル（ログ・セッション・キャッシュ）の権限は、php-fpm プロセスの umask で決まる。デプロイのプロセス（`<USER>`）の umask とは別物である。

実測（2026-09-04）：変更前は systemd の `UMask=0022` が実効値だった。確認は `/proc/<pid>/status` の `Umask` 行で行う。

```bash
sudo grep Umask /proc/$(pgrep -f 'php-fpm: pool www' | head -1)/status
```

この値のもとでは、www-data が作るファイルが 644 になり、その他のユーザーに読み取り権が付く。22節の `o=`（その他はアクセス不可）という設計に反する。従来はデプロイのたびの `chmod -R` が締め直していたが、それは「デプロイの間だけ達成され、次のデプロイまで崩れている」状態である。

設定：

```bash
sudo mkdir -p /etc/systemd/system/php8.5-fpm.service.d
sudo tee /etc/systemd/system/php8.5-fpm.service.d/10-umask.conf > /dev/null <<'EOF'
[Service]
UMask=0007
EOF
sudo systemctl daemon-reload
sudo systemctl restart php8.5-fpm
```

【写し（2026-10-24 に注記）】このブロックの `10-umask.conf` は、本番に書いた内容の写しで、正は本番にある。突き合わせるときは、`cat /etc/systemd/system/php8.5-fpm.service.d/10-umask.conf` の出力とこのブロックを比べる

reload ではなく restart が要る。UMask はプロセスの起動時に決まるため。

配布元のファイルを編集せず drop-in に集約するのは、7節（sshd）・9節（APT）・本節の conf.d と同じ形である。

実測（2026-09-04）：新しいセッションIDのファイルで効果を確認した。

| | 権限 |
|---|---|
| 変更前 | `-rw-r--r--`（644 = `0666 & ~0022`） |
| 変更後 | `-rw-rw----`（660 = `0666 & ~0007`） |

注意：`file_put_contents` は既存ファイルの権限を変えない。同じセッションIDに上書きしても更新日時しか変わらないため、新しいセッションIDを作らないと umask の効果は測れない。Cookie を保存しない curl が新しいIDを作る。

### 判断：open_basedirは設定しない

open_basedirはPHPからのあらゆるファイル操作の範囲を制限する設定であり、防御としての効果はある。しかし採用しない。

理由：

- 設定漏れがあるとアプリが壊れる。Laravelは`/tmp`や`/dev/urandom`にもアクセスする
- 壊れたときのエラーが「ファイルが開けません」という一般的なものになり、原因が設定なのかパスなのか権限なのか判別しにくい
- disable_functionsは壊れても「この関数は無効です」と名指しでエラーが出るのに対し、open_basedirは発見コストが高い
- PHP公式も、セキュリティ機能として完全ではないとしている

※「防御力」と「壊れる確率」だけでなく、「壊れたときに気づけるか」も判断材料になる、という例である。

将来、より機密性の高いものを扱うようになった場合は再検討の対象とする。

### 検証

設定の反映：

```bash
sudo php-fpm8.5 -t
sudo systemctl reload php8.5-fpm
```

**期待する出力**：`test is successful`

効いているかの確認には、phpinfo() ではなく必要な項目だけを出すファイルを使う。phpinfo() はサーバー構成をすべて公開するため、確認したい項目だけを出すほうが露出する情報が少ない。

```bash
sudo tee /var/www/html/check.php > /dev/null <<'EOF'
<?php
echo "disable_functions = ", ini_get('disable_functions'), "\n";
foreach (['exec', 'shell_exec', 'system', 'proc_open', 'popen'] as $f) {
    echo $f, ': ', function_exists($f) ? "ENABLED" : "disabled", "\n";
}
echo "opcache.validate_timestamps = ", ini_get('opcache.validate_timestamps'), "\n";
EOF
```

`http://<SERVER_IP>/check.php` を開き、各関数が`disabled`と表示されることを確認する。`function_exists()`で実際に呼べるかを見ているため、「設定に書いた」ではなく「実際に無効になっている」ことの確認になる。

確認後は必ず削除し、404になることをブラウザで確かめる。

```bash
sudo rm /var/www/html/check.php
```

---

## 17. アプリケーションの配置

### 判断：配置場所は /var/www/portfolio

Linuxには置き場所の慣習がある。

| 場所 | 性質 |
|---|---|
| /var/www/ | Webコンテンツの標準的な置き場所。Nginxの既定も/var/www/html |
| /srv/ | サービスのデータ置き場。仕様上はこちらも正しい |
| /home/`<USER>`/ | ユーザーのホーム |

ホームディレクトリを避ける理由：www-dataがファイルを読むには`/home/<USER>`を辿れる必要があり、ホームのパーミッションを緩めることになる。ホームには`.ssh`など他人に触らせたくないものが入っている。

### 判断：リポジトリの取得はHTTPS

リポジトリがパブリックなため認証が不要である。デプロイキーを作れば管理対象の鍵が1つ増えるが、いま増やす理由がない。将来プライベート化する場合に追加する。

### 手順

```bash
sudo mkdir -p /var/www/portfolio
sudo chown <USER>:<USER> /var/www/portfolio
git clone https://github.com/<OWNER>/<REPO>.git /var/www/portfolio
```

この時点では所有者を`<USER>:<USER>`にしておく。最終的な所有権はファイルが揃ってから一括で適用する（インストールで新しいファイルが増えるため）。

---

## 18. Composer のインストール

```bash
apt-cache policy composer      # Candidate が 2.x であることを確認
sudo apt install -y composer
composer --version
```

実測結果（この手順を実行した時点）：

```
Installed: (none)
Candidate: 2.9.5-1
```

インストール後の確認：

```
Composer version 2.9.5
PHP version 8.5.4 (/usr/bin/php8.5)
```

aptを選ぶ理由：40節の月次手動更新（apt upgrade）の対象になる。公式インストーラで導入すると、更新の経路がまったく無くなる。

【訂正（7-3d-2a）】当初この理由を「unattended-upgradesの自動セキュリティ更新の対象になる」と記載していたが、誤りである。

- 実測：`apt-cache policy composer` → resolute/universeから提供されている
- universeのパッケージは自動セキュリティ更新の対象外である（32節で実測済み）
- 原因は、一般則（aptなら自動更新される）を個別のケースに確認せず当てはめたこと
- 判断（aptを使う）自体は維持する。訂正が必要なのは理由の範囲のみ

【訂正（2026-10-21）】上の「universeのパッケージは自動セキュリティ更新の対象外」も誤りである。32節に、これを裏づける実測は無かった。

- 自動更新（9節）は置き場所（`-security`）で選ぶため、universe のパッケージでも、修正版が置かれれば自動で入る（推測。実測〔2026-10-21〕で、universe の `php8.5-fpm` が `resolute-security` から入っていたことと合っている。32節）
- universe と main の違いは、修正版が配られる保証の有無である。Composer はソースも universe のため、保証が無い（32節）
- 判断（aptを使う）は、この訂正の後も維持する

Composer 1系では本プロジェクトは動かないため、Candidateが1.xの場合は公式インストーラを使う手順に切り替える。

【注意】この操作でphp8.5-intlとunzipが依存関係として導入される。

---

## 19. .env の作成

```bash
cd /var/www/portfolio
cp .env.example .env

sed -i 's|^APP_ENV=.*|APP_ENV=production|' .env
sed -i 's|^APP_DEBUG=.*|APP_DEBUG=false|' .env
sed -i 's|^APP_URL=.*|APP_URL=http://<SERVER_IP>|' .env
sed -i 's|^SESSION_DRIVER=.*|SESSION_DRIVER=file|' .env
sed -i 's|^CACHE_STORE=.*|CACHE_STORE=file|' .env
sed -i 's|^QUEUE_CONNECTION=.*|QUEUE_CONNECTION=sync|' .env
```

【注記（2026-10-24）】`APP_URL` は、HTTPS を有効にした後に、HTTPS のアドレスへ変えた（38節）。上の値は19節の時点のもの

【方針】本番に必要な値は、.env.exampleの既定値に依存せず、すべて明示的に設定する。

.env.exampleは開発環境のテンプレートでもあり、将来変わりうる。「既定値がこうだから設定不要」という前提を手順に持ち込むと、テンプレートが変わったときに手順が静かに壊れる。

なおSESSION_DRIVER / CACHE_STORE / QUEUE_CONNECTIONは、現在の.env.exampleの値と一致している（CACHE_STOREとQUEUE_CONNECTIONは7-3c-2で修正した）。sedは冪等なので、実行しても害はない。

**【追記（7-5b）】メール送信の設定について**

**送信方式はSMTPにした。** 理由は4つである。

1. **13節の方針。** 入れるソフトが減れば、攻撃面も更新の対象も減る。HTTP APIを使うにはパッケージが1つ必要になり、**本番で実行される他人のコードが1つ増え、`composer audit`の対象も1つ増える**
2. **SMTPなら`MAIL_SCHEME`・`MAIL_HOST`・`MAIL_PORT`の3つが意味を持つ。** HTTP APIを選ぶと、この3つは使わない設定として残る
3. **SMTPは共通の規格であるため、送信サービスを乗り換えるときも設定の変更だけで済む。** HTTP APIはサービスごとに違う
4. **設定の段階数が2対6である。** HTTP APIはデプロイを伴う

**`MAIL_SCHEME`を明示する理由。** 実測（2026-09-23）：この値が空欄の場合、Laravelはポートが465なら暗号化する方式を、それ以外なら平文で始まる方式を自動的に選ぶ。**自動で決まるということは、効いている値が`.env`から読めないということである。** この節の方針に従って明示する。

**APIキーは、権限を送信のみに絞り、送信元ドメインを1つに限定したものを使う。** この判断の理由と、**その限界**（全権限のキーが1本でもあると、この限定が効かないこと）は、15節に記録した。

**`SESSION_COOKIE`を明示する理由。** 実測（2026-09-23）：`config/session.php`は、この値が未設定のときの既定値として`APP_NAME`を使う。**そのため`APP_NAME`を変えると、セッションCookieの名前が変わり、既存のセッションが無効になる**（推測。確認していない）。**明示すれば、この結びつきが切れる。**

**この節の表と、本番の`.env`の全キーとの関係。** 実測（2026-09-23）：本番の`.env`には50件のキーがある。**この作業を始める前の時点で、この文書が扱っていたのは9件だけだった**（この節の表が7件、20節が1件、38節が1件）。**残る40件には記載が無い。**

**全キーの一覧をこの節に置くことはしない。** `.env.example`が変わるたびに古くなり、**維持依存が1本増えるためである。** この節の方針は、**判断が必要だったキーを記録することであり、キーを網羅することではない。** 記載の無いキーについて判断が必要になった時点で、その都度この表に足す。

【注意】Linuxのsedは`-i`の後に空文字が不要である（macOSとは書式が違う）。

設定値と理由：

| 項目 | 値 | 理由 |
|---|---|---|
| APP_ENV | production | 本番環境であることの宣言 |
| APP_DEBUG | false | trueのままだとエラー時にスタックトレースや環境変数がブラウザに表示される。.envの中身が実質的に見える |
| APP_URL | サーバーのアドレス | 絶対URL（og:url / og:image）の基点。ここが誤っているとOGPが壊れる |
| SESSION_DRIVER | file | DBを使わないため |
| CACHE_STORE | file | throttleミドルウェアがキャッシュを使う。databaseのままだとcacheテーブルが必要になり、問い合わせページが500エラーになる |
| QUEUE_CONNECTION | sync | キューを使わない方針を明示する |
| DB_CONNECTION | sqlite（変更せず） | どのコードもDBに触れないため。使わない設定が残っている状態である。唯一、明示的に設定しない項目である。DBを使わないため値に意味がなく、変更する根拠もないため |
| APP_NAME | `伊崎孝太郎 ポートフォリオ` | 実測（2026-09-23）：この値が効くのは、メールの差出人の表示名、メール本文の署名、Laravel既定のメールレイアウトのヘッダーとフッター、およびセッションCookieの名前である。**サイトのタイトルには現れない。** 効く場所がすべて自分の受信箱であるため、**受信箱で識別しやすいことだけを基準に決めた**。**サイトのタイトル・ヘッダーのロゴに出るサイト名は、`APP_NAME`ではなく`config/page_meta.php`の`site_name`である**（7-6aで`Kotaro Izaki`にした）。`APP_NAME`は見るのが自分だけの値であるため、**サイト名とは意図して別に持つ**（7-6a）。**再検討の条件：訪問者に届くメール（問い合わせした人への自動返信など）を足したとき。** そのとき`APP_NAME`は訪問者にも見える値になり、別に持つ理由が崩れる |
| MAIL_MAILER | smtp | 送信方式。下の方針を参照 |
| MAIL_SCHEME | smtps | 接続した直後に暗号化する方式。`MAIL_PORT`と対になる。**空欄でも自動的に決まるが、明示する**（下の方針） |
| MAIL_HOST | smtp.resend.com | Resendの受け口 |
| MAIL_PORT | 465 | **平文でやり取りする段階が存在しないポート。** 587は平文で接続してから暗号化に切り替える |
| MAIL_USERNAME | resend | Resendでは固定の文字列であり、アカウント名ではない |
| MAIL_PASSWORD | 値はこの文書に書かない | ResendのAPIキーそのもの。**権限は送信のみに絞り、送信元ドメインを1つに限定したものを使う**（15節） |
| MAIL_FROM_ADDRESS | `<EMAIL>` | 差出人として相手に見えるアドレス。**apexを使う理由は34節** |
| MAIL_FROM_NAME | `${APP_NAME}` | **参照のまま残す。** `APP_NAME`が実際に効く場所がメールであるため、別の値を重ねて書く意味が無い |
| CONTACT_TO | 値はこの文書に書かない | 問い合わせの届け先。**`.env.example`には無く、本番にのみ存在する**<br>【訂正（2026-10-24）】`.env.example` にも、例の値で `CONTACT_TO` がある（4-12 から）。本番にだけあるのは、実際の送り先の値である |
| SESSION_COOKIE | `ikshowcase_session` | **明示しないと`APP_NAME`から作られる**（下の方針） |
| SPAM_MIN_SECONDS | `3` | 問い合わせフォームを開いてから送信までの秒数がこれ未満のとき、送信せずログに記録する。**推測：人間が4つの項目を埋めて3秒で送り終えることは無いため、正当な利用者を止める恐れは小さい。確認していない。** `config/spam.php` の既定値と同じ値である |
| SPAM_MAX_URLS | `2` | 本文に含まれるURL（`http://`または`https://`で始まるもの）がこれを超えると、**送信せず利用者にエラーを返す。** この値は正当な利用者も止めうるが、**このサイトの主な用途が学習の成果と作品の受け皿であり、問い合わせから案件を受けることを主には想定していないため、止める側の代償が軽いと判断した**（2026-09-26）。**再検討の条件：サイトを仕事の窓口として主に使う方向に変えるとき、または公開後にスパム判定の記録が増えたとき。** `config/spam.php` の既定値と同じ値である |
| `MAIL_TIMEOUT` | `10` | SMTPの接続と応答を待つ上限。**従来は`default_socket_timeout`の60秒まで待っており、Nginxのタイムアウトと競合して、利用者にNginxのエラーページが出る状態だった**（実測 2026-09-27）。10秒にすることで、アプリケーションが先に制御を取り戻し、利用者に文面を出せる（16節のタイムアウトの順序）。**コードにも既定値10があるが、19節の方針に従って明示する** |
| `LOG_STACK` | `daily` | ログを日ごとのファイルに分ける。**従来は1つのファイルに溜まり続け、消える仕組みが無かった。** 実測（2026-09-26〜27）：捕まえていない例外1件で約23,500バイトが書かれる（40節） |
| `LOG_CHANNEL` | `stack` | 複数のチャンネルを束ねる仕組みを使う。**現在束ねているのは1本だけだが、この形にしておけば、後から束ねる先を増やせる**（異常時だけ別の場所へ送るなど） |
| `LOG_LEVEL` | `debug` | すべての重大度を記録する。**現状で量が問題になっておらず、`LOG_STACK`を`daily`にしたため溜まっても消える。再検討の条件：ログの量が増えたとき** |
| `APP_LOCALE` | `en` | **このままで問題ない。** 問い合わせフォームのバリデーションのメッセージは、リクエストのクラスが9件すべて日本語で定義しているため、この値が`en`でも利用者には日本語が出る（実測 2026-09-27）。**再検討の条件：フレームワークの既定のメッセージが利用者に見える場面が出たとき** |
| `INERTIA_USE_SCRIPT_ELEMENT_FOR_INITIAL_PAGE` | （不要。消す） | **不要になった（2026-10-09、7-6d）。** サーバー側（inertia-laravel）を v3 に上げ、初期のページのデータは常に`<script>`要素で出力されるようになった。v3 の設定ファイルにこの項目は無く、`.env.example`からも消した。**本番の`.env`に残っている行は、v3 では読まれないため無害だが、デプロイの後に消す。** それまでの経緯：React側（@inertiajs/react）がv3系でこの形式でしか読まず、サーバー側はv2で既定では別の形式で出していたため、`true`にしていた<br>【訂正（2026-10-24）】このキーは、7-8b-4（2026-10-22）で `.env.example` に戻した。7-8b-4 の記録では、開発と本番の `.env` にある。サーバー側の設定（`config/inertia.php`）は、このキーを読まない
| `LOG_DAILY_DAYS` | `35` | 日ごとに分けたログを保持する日数。**月次の確認の間隔をカバーする長さにしている**（40節）。既定の14日では、1ヶ月の間隔で読むと取りこぼす。**コードにも既定値35があるが、19節の方針に従って明示する** |

【写し（2026-10-24 に注記）】この表は、判断が要ったキーとその値の写しで、正は本番の `.env` にある（すべてのキーは載せていない。上の方針）。突き合わせるときは、秘密の値を画面に出さないように、キーの名前だけを `grep -oE '^[A-Z_]+=' .env` で出して表と比べ、秘密でない値は、キーを指定した `grep` で見る

APP_DEBUG=falseの副作用：エラーの詳細が画面に出なくなるため、問題が起きたときは`storage/logs/`の日ごとのログ（`laravel-<日付>.log`。40節）を読むことになる。`laravel.log`というファイルは無い（2026-09-27 に日ごとに分ける方式へ変えた。40節）。

【注記（2026-10-24）】「`laravel.log`というファイルは無い」は、2026-10-09 の時点の記載である

注意：ログは www-data が所有し、php-fpm の umask に従って 660 で作られる（16節）。`<USER>` は www-data グループに属していなかったため（30節の実測 2026-08-23）、sudo なしでは読めなかった。2026-10-09 から www-data の補助グループに属するため（22節）、sudo なしで読める。実測（2026-10-09）：`storage/logs/` の `.log` 2件が、どちらも `test -r` で読めた。

```bash
tail -50 /var/www/portfolio/storage/logs/laravel-$(date +%F).log
```

なおSESSION_SECURE_COOKIEは、本節では設定しない。HTTPSを有効にした後の38節で追加する。本番の.envの全体像を把握する場合は、38節もあわせて参照すること。

【注記（2026-10-24）】38節で追加した

**【追記（7-5e）】問い合わせへの返信**

**問い合わせへの返信の経路**

**通知メールの`Reply-To`には、フォームに入力された送信者のアドレスと名前を入れている。** 実装は`app/Mail/ContactMail.php`の`envelope()`にある。

**`From`に送信者のアドレスを置かない理由**：`From`のドメインに対してSPF・DKIM・DMARCの認証が行われる。**送信者のアドレスを`From`に置くと認証が揃わず、なりすましと同じ形になる。**

**したがって、通知メールにそのまま返信すれば、送信者に届く。**

**実測（2026-09-29）**：本番のフォームから送信し、届いた通知に返信して、入力したアドレスに届くことを確認した。

**`Reply-To`が消えても、アプリは動き、デプロイも通る。** 気づくのは「次に問い合わせが来て、返信しようとしたとき」であり、問い合わせは稀なため**気づくまでが長い。** そのため、**`Reply-To`の内容を検証するテストを置いている**（`tests/Feature/ContactTest.php`）。

**外から連絡する手段について**

**問い合わせフォーム以外の連絡手段を、サイト上に置いていない。** 公開のメールアドレスも置かない。

**理由**：このサイトの用途は、学習と作品の受け皿、および就職・案件への応募の際の提示である。**問い合わせからやり取りが発生することがほとんど無い。** 発生した場合も、個人のアカウントから返信すれば足りる。

**頻度が増えたら、公開用のアカウントを別に用意する。** 増えたかどうかは、**通知メールが溜まることで分かる。** 件数を数える仕組みは置かない。

**公開用のアカウントを別に用意する理由**（そのときのために書いておく）：**一度公開したアドレスは、こちらが消せない場所に残る。** 相手の手元、検索エンジンの記録、収集業者の一覧。**やめるときにアカウントごと消せば、以後のメールはバウンスし、相手には「届かなかった」が返る。消せないアドレスを公開すると、やめ方が「放置」になり、相手は届いたと思って待ち続ける。**

**受け入れた穴**

| 穴 | 扱い |
| --- | --- |
| **連絡の経路が、問い合わせフォーム1つだけである。** GitHub のプロフィールからもサイトのフォームへ誘導する方針のため（7-5c-2 の判断20）、**どの経路も同じ場所に着く。フォームが壊れると、訪問者が使える手段が1つも無くなる** | **受け入れる。** 2026-10-08 に再判断し、**引き続き受け入れる**（7-6c）。理由：GitHub に来る人は先にサイトを見ており、GitHub はフォームと別の経路にならない。問い合わせからのやり取りはほとんど発生しない（上の理由）。**見直す条件：問い合わせが増え、専用の連絡用アカウントを用意するとき**（7-5e の判断） |
| **個人のアカウントから返信すると、相手の手元に個人のアドレスが残る。** これは取り消せない | 受け入れる |
| **送信が失敗したときの文面に、代わりの連絡手段を書いていない。** 訪問者には「失敗した」ことは分かるが、次の手が無い | 2026-10-08 に再判断し、**変えない**（7-6c）。代わりの手段を書くには公開の連絡先が要り、公開の連絡先を置かないという判断（この節の上の段落、7-5e）と食い違う。**見直す条件：上の行と同じ**（専用のアカウントを用意したとき、その連絡先を失敗の文面に書く） |

【追記（2026-11-03）】7-9f で、問い合わせの失敗のときの振る舞いを確かめ、次のように決めた（人）。詳細は `docs/development.md` の11節。

- 上の表の「代わりの連絡手段を書いていない」は、今のまま（見直す条件も同じ）
- **`invalid_token`**（フォームを表示した時刻を暗号化した値が復号できないとき）の文面を、「お手数ですが、入力した内容をコピーしてから、ページを再読み込みして、もう一度お試しください。」に直した（`d60aa4e`）。今までの案内のとおり再読み込みすると、入力が消えることを手元で確かめたため（2026-11-03）
- **419（CSRF の不一致）は、今の Laravel（13.34.0）では、今のブラウザからはまず起きない。** ブラウザが付ける `Sec-Fetch-Site: same-origin` があれば、トークンを見ずに通すため。セッションが切れていても、送信は成功する（手元で確かめた。2026-11-03）。起きても、Inertia の失敗の枠に英語の「419 | Page Expired」が出て、閉じれば入力は残る。自前のエラーページには変えない
- **通信が切れたときのずれ**は今のまま。メールを送った後に切れると、画面には何も出ず、もう一度送ると同じメールが2通届く（推測。2通届く形は手元で確かめた）。**再検討の条件：重複や「送れたか分からない」という声が届いたとき**

---

## 20. 依存パッケージのインストール

```bash
composer install --no-dev --optimize-autoloader --no-interaction
```

| オプション | 意味 |
|---|---|
| --no-dev | require-dev（PHPUnit、Pint、Sailなど）を入れない |
| --optimize-autoloader | クラスの場所を事前に一覧化する。実行時にファイルを探す処理が消える |
| --no-interaction | 対話プロンプトを出さない |

**`--no-dev`を選ぶ理由**：開発用のツール（PHPUnit、Pint、Sailなど）は本番の実行に不要であり、本番に置かない。

続けてAPP_KEYを生成する。

```bash
php artisan key:generate
php artisan about --only=environment
```

【重要】確認には`php artisan about`を使い、grepで.envのAPP_KEYを表示しないこと。APP_KEYは秘密情報であり、画面やログに残すべきではない。

APP_KEYはセッションとCookieの暗号化、および問い合わせフォームの時間トラップ（Crypt）に使われる。.envにしか存在せずgitには入らないため、サーバーを作り直すと新しい鍵になる。

【記録】laravel/tinkerとpsy/psyshはrequire（require-devではない）に入っているため本番にも導入される。CLIからしか使えないためWeb経由のリスクはないが、本番に不要なものが入っている状態である。require-devへの移動はLaravelの自動検出に影響するため、単純な移動では済まない。

---

## 21. アセットのビルド（CI で行う）

### サーバーに Node.js を入れない（7-4e）

アセットのビルドは CI（GitHub Actions）で行う。**サーバーに Node.js は入れない。**

理由：

- **サーバー上で他人が書いたコードを実行しないため。** `npm ci` は数百の依存を取得し、`npm run build` はそれらのビルドツールを走らせる。これらはいずれも他人が書いたコードで、7-4e より前はそれが本番サーバーで動いていた。ビルドを使い捨ての CI マシンへ移し、サーバーへは成果物（`public/build/` の中身）だけを送る。
- `package.json` は `"engines": { "node": "^24" }` を宣言している。7-4e より前、サーバーは apt の Node 22 で `npm ci` していたため宣言と実態が食い違い、`npm WARN EBADENGINE` が出ていた。**Node がサーバーから無くなることで、この食い違いは解消した。** ビルドを行うのは CI（`ci.yml` と `deploy.yml` の `build` ジョブ）だけになる。

CI が検証するビルドと、本番に載るビルドは別のワークフローファイル（`ci.yml` と `deploy.yml`）にある。7-4g より、Node の版は両方とも `package.json` の `engines` から読むため、版を揃える作業は要らなくなった（下記）。ただし `npm` のコマンドとステップの構成は依然として2箇所にあり、片方を変えたらもう片方も合わせる必要が残っている。

【注記（2026-10-24）】CSS の未定義の変数の検査は、意図して `ci.yml` にだけある（30節の、CSS の変数の検査の小見出し）。合わせる必要があるのは、ビルドの手順である

**Node の版の宣言が1箇所になった（7-4g）**

`ci.yml` と `deploy.yml` の `setup-node` ステップは、`node-version: 24` という値の直書きをやめ、`node-version-file: package.json` にした。`setup-node` が `package.json` の `engines.node` を読み、そこからビルドの Node の版を決める。

実測（2026-09-15）：CI のログに次の出力があった。

```
Resolved package.json as ^24
Found in cache @ /opt/hostedtoolcache/node/24.20.0/x64
```

`engines.node` の `^24` は **24.20.0** に解決された。以前の `node-version: 24` と同じ意味である。

これにより、新しい結びつきができた。**`engines` を変えると、ビルドの Node の版が変わる。** これまで `engines` は `npm` が `EBADENGINE` の警告を出すための宣言であり、ビルドの Node の版そのものを決めるものではなかった。7-4g からは、宣言がそのままビルドの入力になる。

デプロイで成果物がサーバーへ届く経路は30節、CI 側は `.github/workflows/deploy.yml` を参照。

Node.js の実際の削除（apt パッケージの除去）を行った。新方式（7-4e）が本番で成功したことを確認したうえで、2段階に分けて進めた。取り消しにくい操作のため、各段階の実行前に `--dry-run` で削除対象を一覧確認した。実測（2026-09-10）：

1. `nodejs` と `npm` を `purge` する前に `--dry-run` で確認した：**144個が削除対象**。すべて JavaScript / Node の生態系で、PHP・nginx・SSH・systemd の系統は1つも含まれていなかった。実行後、`which node npm` が何も返さないこと、nginx と php-fpm がともに `active` であること、サイトの表示に問題が無いことを確認した。
2. **Node が無い状態で `Deploy` ワークフローを実行し、緑になることを確認した。** 7-4e の目的（サーバーからビルド用のランタイムを無くす）の達成確認にあたる。
3. 不要になった依存を `autoremove --purge` する前に `--dry-run` で確認した：**さらに316個**。実行後、nginx と php-fpm がともに `active`、`nginx -t` が成功すること、サイトの表示に問題が無いことを確認した。

【注記（2026-10-24）】1と3の「サイトの表示に問題が無い」について、見たページの記録は無い

合計460個（144 + 316）が削除された。32節の保留3件についての確認は、この翌日に別途行った。

316個の内訳には、`node-*`（200個以上）や `libjs-*`、Node が使う C ライブラリに加え、**X11 と描画関連**（`x11-common` `x11-utils` `xdg-utils` `libx*` `mesa-*` `libgl1` `libvulkan1` など）、Perl のユーティリティ、**`alacritty`（ターミナルエミュレータ）**、`gyp`、`wabt`、`nodejs-doc` が含まれていた。**つまり、当初 `apt install npm` の一言で、画面の無いサーバーに X11・グラフィックスドライバ・ターミナルエミュレータまで入っていた。** これは「サーバーにビルド用のランタイムを入れない」という7-4e の判断を裏づける観測である。正確な依存の連鎖は追っていない。`xdg-utils`（URL を既定のアプリで開く仕組み）を経由していると考えられるが、**これは推測であり、確認していない。**

削除前に、`libssl-dev`（開発用ヘッダ）は削除対象に含まれるが、`libssl3`（nginx と PHP が使う本体）は含まれないことを確認したうえで実行した。実行後の nginx / php-fpm の稼働確認は、この点が実際に壊れていないことの裏づけにもなっている。

### 移行前の記録（サーバーでビルドしていた頃）

以下は 7-4e より前、サーバー上で `npm ci` / `npm run build` を実行していた頃の記録である。ビルドを行う場所が CI の1か所になったため、「環境をまたいで成果物が一致する」という要件そのものが無くなった。記録は残す。

7-4e より前の手順は次のとおりだった（`sudo apt install -y nodejs npm` の後）。

```bash
cd /var/www/portfolio
npm ci
npm run build
```

`npm install`ではなく`npm ci`を使う理由：package-lock.jsonの内容をそのまま再現し、ロックファイルを書き換えないため。本番では「開発環境と同じ依存を再現する」ことが目的である。

【重要】node_modulesを開発機からサーバーへコピーしてはならない。rolldown（Viteのバンドラ）はプラットフォームごとに異なるネイティブバイナリを使うため、必ずサーバー上でnpm ciを実行する。

【注記（2026-10-24）】これは、サーバーでビルドしていた頃の注意である。今はサーバーで `npm ci` をしない（この節の冒頭）

### 実測結果

| 処理 | 最大メモリ | 所要時間 | swap使用 |
|---|---|---|---|
| npm ci | 251MB | 11.7秒 | 0 |
| npm run build | 294MB | 2.7秒（ビルド本体791ms） | 0 |

2GBのサーバーで、swapを一切使わずに完了した。「小さいVPSではビルドが落ちるのではないか」という懸念は否定された。

計測方法：

```bash
free -m
/usr/bin/time -v npm run build 2>&1 | tail -30
free -m
```

### 実測結果：ビルド成果物が環境をまたいで一致する

開発機（Node 24 / macOS / arm64）とサーバー（Node 22 / Linux / x86_64）でビルドし、成果物を比較した。

| 項目 | 開発機 | サーバー | 判定 |
|---|---|---|---|
| JSファイル名 | app-CYEMFStJ.js | app-CYEMFStJ.js | 一致 |
| JSサイズ | 416,091 bytes | 416,091 bytes | 一致 |
| CSSファイル名 | app-BqLPbuc1.css | app-BqLPbuc1.css | 一致 |
| CSSサイズ | 58,220 bytes | 58,220 bytes | 一致 |

Viteは内容から算出したハッシュでファイル名を決めるため、名前とサイズが一致することは中身が同一であることを意味する。

Nodeのメジャーバージョン差もCPUアーキテクチャの差も、ビルド結果に影響しないことが実測で確認できた。

【この実測の有効範囲】

この結果は、以下のバージョンの組み合わせに対するものである。

```
開発機 : Node 24.9.0（手動管理）
本番   : Node 22.22.1（apt。自動セキュリティ更新で上がりうる）
CI     : node-version: 24 の指定（実行時の最新 24.x が入る）
```

どの環境もバージョンが固定されていない。aptで導入したNodeはunattended-upgradesの対象であり、CIのsetup-nodeは実行のたびに最新のパッチ版を取得する。

【注記（2026-10-24）】これは、7-4e より前の時点の記載である。今は本番に Node が無い（この節の冒頭）

【補足：npmのバージョンとUbuntuでのパッケージ構成】

npmのバージョンも記録しておく。

```
開発機 : npm 11.6.4
本番   : npm 9.2.0
```

Ubuntuではnodejsとnpmが別パッケージであり、npmパッケージが古い（9.2.0）。Node 22に本来同梱されるnpm 10系ではない。

したがってこの実測は「その時点での一致」を示すものであり、将来にわたって一致することを保証するものではない。

実害は小さいと考えられる。ビルド結果の決定性は主にバンドラとpackage-lock.jsonによって担保されており、Nodeのパッチ差が出力を変えることは稀である。ただし「保証されている」わけではない。

```
実測は時点の記録であって、将来の保証ではない。
```

【engines宣言との不一致について（7-4e で解消）】

7-4e より前、`package.json`は`"engines": { "node": "^24" }`を宣言する一方で本番サーバーは apt の Node 22 で`npm ci`しており、実行のたびに`npm WARN EBADENGINE`が出ていた。これは意図的な一時措置だった（開発と CI を 24 に揃え、本番の Node は一時的なものと位置づけていた）。

7-4e でビルドを CI へ移し、サーバーでは `npm` を実行しなくなった。ビルドを行うのは `ci.yml` と `deploy.yml` の `build` ジョブだけで、7-4g からは両方とも `engines` の `^24` を `node-version-file` 経由で直接読む。**宣言と実態の食い違いは解消した。**

【npm依存の脆弱性について】

`.npmrc`に`audit=true`が設定されており、`npm ci`のたびに監査が走る。本手順の実行時点でhigh severityの脆弱性が6件報告された。

```bash
npm audit --omit=dev --audit-level=high
→ found 0 vulnerabilities
```

本番依存（dependencies）には脆弱性がなく、6件はすべてdevDependencies（ビルドツール）側である。ブラウザに配信される成果物には含まれない。

CIに`npm audit`のゲートを設ける件は別Issueとして管理していたが、7-4cで対応した。

7-4cでCIに2種類のゲートを追加した。1つがこの`npm audit`で、もう1つは本番と同じ依存構成でページが表示できるかの確認である（31節）。

`npm audit`のゲートは二段にした。1段目は本番に載る依存（`--omit=dev`）を対象にhigh以上で失敗させ、2段目はdevを含む全依存を対象にcriticalで失敗させる。本番に載るかどうかで基準を変えており、開発だけに載る依存には緩い。緩めてよいと判断したのは、`ci.yml`（このワークフロー）がsecretsを一つも使っておらず、ビルド時に悪意あるコードが動いても被害の上限が「CIが落ちる・遅くなる」に留まるためである（実測：`ci.yml`にsecretsの参照は無い）。7-4dで`deploy.yml`にsecretsが入ったが、これは別のワークフローファイルであり、この判断の前提（`ci.yml`にsecretsが無いこと）は変わっていない。`deploy.yml`も、`npm ci`とビルドを行うジョブ（`build`）はsecretsを使わず、secretsを受け取るジョブ（`deploy`。別のマシンで動く）ではnpmを動かさない（2026-10-20に`deploy.yml`を読んで確認。30節）。

実測（2026-09-06）：報告されるhighは7件で、上記の6件から増えている。`--omit=dev`では0件のままである。したがって1段目・2段目とも緑であり、この7件は今回直さない。すべてdev側のビルドツール由来で、ブラウザに配信される成果物には入らないためである。

`composer audit`はレベル指定なし（1件でも出れば失敗）のまま変えていない。`npm audit`を二段にしたのと非対称だが、composer側は現在0件であり、緩めれば将来の検出を取りこぼすだけで、緩める理由がない。

なお`npm audit fix`はサーバー上で実行してはならない。package-lock.jsonはリポジトリ管理下のファイルであり、サーバーで書き換えるとgit管理外の差分が生まれる。

---

## 22. 所有権とパーミッション

```bash
cd /var/www/portfolio
sudo chown -R <USER>:www-data .
sudo chmod -R u=rwX,g=rX,o= .
sudo chmod -R u=rwX,g=rwX,o= storage bootstrap/cache
sudo find . -type d -exec chmod g+s {} +
```

| 操作 | 内容 |
|---|---|
| chown | 所有者は`<USER>`（デプロイする人）、グループはwww-data（実行する人） |
| 1つ目のchmod | 所有者は読み書き、グループは読み取りのみ、その他は一切アクセス不可 |
| 2つ目のchmod | storageとbootstrap/cacheのみグループにも書き込みを許可 |
| find + g+s | 全ディレクトリに setgid を付ける |

【注記（2026-10-24）】`bootstrap/cache` のグループ書き込みは、その後に締めた（29節）。2つ目の `chmod` は、22節の時点の手順である

大文字のXを使う理由：ディレクトリには中を辿るための実行権限が必要だが、通常のファイルには不要である。Xは「ディレクトリ、または既に実行権限があるファイル」にのみ実行権を付けるため、artisanなどを壊さない。

o=（その他は権限なし）にする理由：644にすると.envが誰でも読める。www-dataはグループとして読めるため、これで十分である。

setgidを付ける理由：このディレクトリに新しく作られるファイルが自動的にwww-dataグループになる。`<USER>`がstorageに書いたときにグループが`<USER>`になるとwww-dataが読めなくなる。

setgid を全ディレクトリに付ける理由：デプロイで新しく作られるファイルのグループが www-data を継承するようにするため。付けないと、作成者（`<USER>`）のプライマリグループである `<USER>` になり、www-data が読めなくなる。デプロイのたびに chgrp で直す方式（30節の旧手順）を不要にするための前提である。

実測（2026-09-04）：対象は 2003 ディレクトリ。付与後に touch で作ったファイルのグループが www-data になることを確認した。

実測（2026-09-04）：setgid は新しいディレクトリへ継承される。`storage/framework/cache/data/` 配下に www-data が実行時に作ったディレクトリ（`4c`、`fa`）が `drwxrws---` で setgid を持っていた。一度付ければ、以後デプロイで作られるディレクトリにも自動的に付く。

**作業用ユーザーを www-data の補助グループに入れた（2026-10-09、7-6d）。** `sudo usermod -aG www-data <USER>` を実行し、ログインし直して `id -Gn | tr ' ' '\n' | grep -cx www-data` が `1` になることを確かめた。それまでは属していなかった（30節の実測 2026-08-23）。

- 理由：属していないと、`<USER>` が www-data のグループのディレクトリに `chmod` したとき、setgid が黙って落ちる（30節の `chmod(2)` の制約）。依存が変わるデプロイで、composer が展開に使う `unzip` がこの形で setgid を落とし、`vendor/` のファイルのグループが `<USER>` になった（30節の【7-6a】と、その訂正）。属していれば、この落ち方が起きない（開発用のコンテナでの実験。2026-10-09。本番では未確認）
- 増える権限：`<USER>` は、すでに sudo を持ち、`/var/www/portfolio` の所有者でもある。www-data のグループの権限（php-fpm が作る 660 のログやセッションなど）が加わっても、できることは実質的に増えないと判断した。15節が警戒する連鎖（www-data を取られたところから `<USER>` を経て root に届く）は、向きが逆のため、この変更では生まれないと考えている（推測）。CI の鍵は `command=` で `bin/deploy.sh` しか動かせない（30節）
- 採らなかった方法：composer に `unzip` を使わせない（PHP の zip 拡張で展開させる）。composer の文書化されていない選び方に依存するため
- 見直す条件：デプロイ専用のユーザーを作るとき（そのユーザーを www-data に入れるか、作業用ユーザーを外すかを、改めて決める）。作業用ユーザー（CI の鍵も同じユーザー）が www-data のグループの権限を持つことは、それまで受け入れる（2026-10-09）
- 6節・19節・30節で「属していない」を前提にしていた箇所は、ここを指す

`-exec ... +` を使う理由：`\;` は見つかったパスごとに `chmod` を起動する。`+` はまとめて渡すため、2003 件でも起動が数回で済む（出典：find(1)）。

### 検証（権限の表示を読むのではなく、実際に試す）

```bash
sudo -u www-data test -r .env && echo "readable" || echo "NOT readable"
sudo -u www-data test -w storage/logs && echo "writable" || echo "NOT writable"
```

www-dataが.envを読めないとLaravelが起動せず、storage/logsに書けないとログが残らない。どちらも「500エラーだけ出て原因が分からない」典型的な詰まり方になる。

---

## 23. 各種キャッシュの生成

```bash
(umask 027 && php artisan config:cache && php artisan route:cache && php artisan view:cache)
php artisan about --only=cache
```

**上のコマンド例が`(umask 027 && …)`の形になっているのは、次の理由による。** 実測（2026-09-23）：この形で実行した直後の`bootstrap/cache/config.php`は640で、グループはwww-dataだった。**7-4bで定めたumask 027はデプロイの手順の中に置かれているため、手作業の実行には効かない。** 38節が記録しているとおり、素のまま実行するとシェルのumask（0002）に従って664になる。**このファイルにはメール送信のAPIキーが入る**ため（15節）、22節が定めたその他に対して閉じる設計のとおりにする。29節が同じ形で実行している。

【重要】config:cacheを実行すると、Laravelは以後.envを読まなくなる。すべての設定値がbootstrap/cache/config.phpにまとめられ、そこから読まれる。

.envを書き換えても、config:cacheをやり直すまで反映されない。APP_URLをドメインに変更する際なども、必ずconfig:cacheをやり直すこと。

route:cacheは、ルート定義に無名関数（クロージャ）が含まれていると「Unable to prepare route for serialization. Uses Closure.」で失敗する。その場合はクロージャをコントローラに移すか、route:cacheを使わない。

---

## 24. ファイル権限に関する重要な性質

config:cacheを実行した直後のbootstrap/cacheを確認すると、生成されたファイルは`-rw-rw-r--`（664）になっている。22節で設定したo=（その他は権限なし）が効いていない。

理由：chmodは既存のファイルにしか効かない。新しく作られるファイルには、そのときのumaskに従った権限が付く。

```
ファイル単位の権限は、新規作成のたびにリセットされる。
ディレクトリの権限が、実質的な防御線になっている。
```

bootstrap/cacheは`drwxrws---`であり、その他はディレクトリを辿れない。中のファイルの権限がどうであれ、ディレクトリに入れなければ開けない。プロジェクトのルート自体もo=のため、そもそも中に入れない。

したがって現状で実害はないが、より明示的にするなら、デプロイ手順でumask 027を設定してからコマンドを実行する方法がある。

【注意：これは「その他のユーザー」に対する話である】

上記で「実害がない」としたのは、others（所有者でもグループでもないユーザー）に対する防御についてである。ディレクトリを辿れないため、中のファイルの権限がどうであれ開けない。

一方、www-dataに対する防御は別の話であり、まだ緩い状態にある。

bootstrap/cacheにはグループ（www-data）の書き込み権限が残っている。bootstrap/cache/config.phpはLaravelが起動時に読み込むPHPファイルであり、ここに書き込めるということは実質的に任意のコードを実行させられることを意味する。

これは15節で挙げた残るリスクと同じである。

【注記（2026-10-24）】このグループ書き込みは、その後に締めた（29節）。上の「まだ緩い状態」は、24節の時点の記載である

対処：デプロイ時に`<USER>`がキャッシュを生成し、www-dataには読み取り権限だけを与える。サイトの表示を確認した後に適用する（持ち越しの台帳 `docs/ledger.md` を参照）。

【注記（2026-10-24）】この対処は済んだ（29節。2026-08-23）

【7-4b で方式を変更】この節は「chmod で締め直す」ことを前提に書かれている。7-4b で、全ディレクトリへの setgid 再帰付与（22節）とデプロイ時の umask 027（30節）により、新規ファイルが最初から 640 / 750・グループ www-data で作られるようになった。締め直す作業そのものが不要になっている。

この節が説明する性質（chmod は既存にしか効かない）は変わらない。変わったのは、その性質への対処の仕方である。

mode を渡す経路が2つあることにも注意が要る（実測）。umask から権限を予測するには、プログラムが渡す mode を知る必要がある。Laravel は場所によって 0666 と 0777 を使い分けている。

実測（2026-09-04）：同じ `bootstrap/cache` の中で権限が2種類に分かれる。

| ファイル | 渡す mode | umask 0002 | umask 027 |
|---|---|---|---|
| config.php（config:cache） | 0666 | 664 | 640 |
| routes-v7.php（route:cache） | 0666 | 664 | 640 |
| packages.php（package:discover） | 0777 | 775 | 750 |
| services.php（同上） | 0777 | 775 | 750 |
| storage/framework/views/*.php（view:cache） | 0777 | 775 | 750 |

確認方法：`view:clear` と `view:cache` を実行し、生成直後の権限を見た（`-rwxrwxr-x` = 775 = `0777 & ~0002`）。

---

## 25. Nginx のサーバーブロック設定

14節で作成した暫定の`default`設定を、ここで本来のアプリ用serverブロックに置き換える（ソケットパスや`fastcgi-php.conf`の説明は14節を参照し、ここでは繰り返さない）。

7-3d-1で、1ファイル1ブロックから2ファイル2ブロックになった。最終形は以下。

【注記（2026-10-24）】これは25節の時点の最終形である。HTTPS を有効にしたときに置き換えた。今の設定の写しと、本番と突き合わせる手段は36節にある

【注記（2026-11-08）】この全文は HTTPS にする前のもので、今の設定ではない。今の設定は36節の写しを見る

`/etc/nginx/sites-available/portfolio`：

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name new.ikshowcase.site;

    # ドキュメントルートは public/ を指す。
    # これにより .env / app/ / vendor/ は Nginx から到達できない。
    root /var/www/portfolio/public;
    index index.php;

    charset utf-8;

    # Nginx のバージョンをレスポンスヘッダとエラーページから隠す
    server_tokens off;

    # 公開前の暫定措置。中身が揃い apex へ切り替える 7-9 で外す。
    auth_basic "Restricted";
    auth_basic_user_file /etc/nginx/.htpasswd;

    # 証明書の取得・更新はこの経路を通るため、認証の対象から外す。
    # 置き場所はリポジトリの外に置く。certbot がここへファイルを書くため、
    # public/ を継承させるとサーバー上のリポジトリが汚れる。
    location ^~ /.well-known/acme-challenge/ {
        auth_basic off;
        root /var/www/certbot;
    }

    # 静的ファイルが実在すればそれを返し、なければ index.php に渡す
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    # PHP は PHP-FPM に渡す
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php-fpm.sock;
    }

    # ドットファイルへのアクセスを拒否する。
    # ただし .well-known は Let's Encrypt の証明書取得に必要なため除外する。
    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

【前提となる節】本節の設定は次に依存する。上から順に再構築する場合は、これらを先に実施すること。

| 設定 | 依存先 |
|---|---|
| `auth_basic_user_file`が参照する`/etc/nginx/.htpasswd` | 33節 |
| acme-challengeの`root`が指す`/var/www/certbot` | 35節 |

（`nginx -t`を通過しても、これらが存在しなければ実行時にエラーになる可能性がある。この挙動は未検証である。）

`/etc/nginx/sites-available/default-deny`（新設）：

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name _;

    return 444;
}
```

有効化：

```bash
sudo ln -s /etc/nginx/sites-available/default-deny \
           /etc/nginx/sites-enabled/default-deny
sudo nginx -t
sudo systemctl reload nginx
```

### 判断の理由（初期構築時）

- **`root`を`public/`に置くことが、構造による境界である。** アプリケーションコードや`.env`はNginxのドキュメントルートの外にあるため、設定ミスによる漏洩ではなく「そもそも到達経路がない」状態になる
- **`try_files $uri $uri/ /index.php?$query_string;`がフロントコントローラへの委譲である。** 実在するファイルはNginxが直接返し、それ以外は全てLaravelが受け取る
- **defaultサイトは削除ではなく`unlink`で無効化した。** `/var/www/html/index.nginx-debian.html`と`/etc/nginx/sites-available/default`はNginxパッケージが管理するファイルであり、手で削除するとパッケージ再インストール時に復活して追跡しにくい状態を作るため、参照経路を断つにとどめた。7-3d-1で受け皿のブロックを新設した際も、パッケージ管理下の`default`を書き換えるのではなく`default-deny`という別ファイルを作成した。同じ判断の延長である
- **意図的に入れなかった設定が2つある。** `location = /robots.txt`はLaravel側のルートで扱うため。`error_page 404 /index.php`は、botによる`.php`スキャンでPHPプロセスを起動させないため

### 判断の理由（7-3d-1 で追加）

- **`server_name _;`は「すべてに一致する」記号ではない。** 実際は「どのHostヘッダとも一致しない名前」であり、すべてが落ちてくるのは`default_server`の効果である。したがって名前を明示しただけでは不十分で、`default_server`を別ブロックへ移す操作が別途必要になる
- **一致しないリクエストは301ではなく444で切る。** 到達するのはIP直打ちか、第三者がこのサーバーへ向けた名前でのアクセスであり、ほぼ自動走査である。転送は「本物はこちらにある」と案内することになる。444は応答を返さず接続を閉じるため、消費する資源が最も少ない
- **`default_server`はIPv4とIPv6の両方に置く。** 片方だけだと、もう片方は引き続きポートフォリオ用ブロックに落ちる。8節でufwをv4/v6の両方で確認したのと同じ形の取りこぼしである。このサーバーには実在するIPv6アドレスが割り当てられているため、机上の話ではない
- **記述の順序に制約がある。** `default_server`は同じ待ち受けに1つしか置けない。ポートフォリオ側から外してから受け皿側に付けないと、`nginx -t`が`duplicate default server`で失敗する

### 検証

サーバー上（IPv6側）：

```bash
curl -s -o /dev/null -w '%{http_code}\n' -g 'http://[::1]/'
curl -s -o /dev/null -w '%{http_code}\n' -g -H 'Host: new.ikshowcase.site' 'http://[::1]/'
```

期待する出力：`000`、`401`

作業端末から（IPv4側）：

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://<SERVER_IP>/
curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: example.com' http://<SERVER_IP>/
curl -s -o /dev/null -w '%{http_code}\n' -u '<USER>' -H 'Host: new.ikshowcase.site' http://<SERVER_IP>/
```

期待する出力：`000`、`000`、`200`

`000`は「HTTPの応答コードが返らなかった」という意味であり、444が働いた証拠である（エラーではない）。

3つ目の検証（`Host`ヘッダを付けてIPへ直接アクセスする）の意味：DNSを経由せずサーバーを名指しで確かめる手段が残っている。1節でICMPを含めたのと同じ、観測できる手段を自分から捨てないという判断である。

名前を経由した経路全体の確認は、DNSの設定が済んだ後に行う必要があるため、34節の検証に置いている。本節の検証は、DNSの状態に関わらずNginxの設定だけを対象とする。

### 暫定設定を元に戻す

14節で`/etc/nginx/sites-available/default`を書き換えたが、これはパッケージが管理している設定ファイルである。`sites-enabled`から外した後は、この内容が使われる経路が無い。元に戻す。

```bash
sudo cp /etc/nginx/sites-available/default.bak /etc/nginx/sites-available/default
dpkg -V nginx-common
sudo rm /etc/nginx/sites-available/default.bak
```

期待する出力：`dpkg -V`が無出力であること。

### 判断の理由（暫定設定を元に戻す）

- 自分の内容で保持し続けると、`nginx-common`が更新されるたびに上書き確認が出る。5節で、上書き確認が出たら止めて確認すると決めた事象を、自分で作り続けることになる
- reloadは不要。`default`は`sites-enabled`にリンクされていないためNginxは読んでいない
- 検証：`dpkg -V`の無出力は、パッケージが記録している内容と実物が一致したことを意味する。`default.bak`がパッケージ本来の版と一字一句同じだったことの証明でもある（上の `dpkg -V` の無出力による。実行した日の記録は無い）

この構成は、36節（HTTPSの有効化）で置き換わる。本節の時点では80番でサイトを配信し、36節で80番を転送専用に変え、443番のブロックを追加する。

---

## 26. メモリの実測と max_children の根拠

実測値（2026-08-23）：

| 測り方 | master | worker | 合計 |
|---|---|---|---|
| RSS | 37.9MB | 43.4MB / 47.4MB | 128.7MB |
| PSS | 16.8MB | 18.2MB / 22.1MB | 57.1MB |
| systemd cgroup | — | — | 60.2MB |

測定コマンド：

```bash
ps --no-headers -o rss,args -C php-fpm8.5
systemctl status php8.5-fpm --no-pager | head -20
for p in $(pgrep -x php-fpm8.5); do echo -n "$p "; sudo awk '/^Pss:/ {print $2, "kB"}' /proc/$p/smaps_rollup; done
```

【測定条件について】16節のメモリ実測（poolプロセス各約13MB）は、Laravelアプリを配置する前、PHP-FPMを入れた直後の値である。この節の実測（各43.4MB / 47.4MB）は、実アプリとOPcacheが稼働した後の値であり、前提が異なる。両者は同じ基準の数値ではないため、比較・参照の際は測定時点の違いに注意すること。

### 判断の理由

- **RSSで`max_children`を計算してはいけない。** RSSは共有ページ（共有ライブラリ、OPcacheの共有メモリ、copy-on-writeの未変更ページ）をプロセスごとに重複計上するため、workerあたりの増分を過大に見積もる
- **PSS合計57.1MBがcgroupの60.2MBとほぼ一致したことが、読み方の検算になった**
- **worker 1つあたりの実質増分は約20MB。** `max_children = 10`にするとPHP-FPM全体が約220MB、総メモリ1961MBの11%になる見込み（実際の変更は27節）
- **swapには依存しない前提で決めた**（16節の方針を参照）

---

## 27. PHP-FPM の pm.max_children を 5 → 10 に変更

26節の実測にもとづき、`/etc/php/8.5/fpm/pool.d/www.conf`を直接編集した。

```bash
sudo cp /etc/php/8.5/fpm/pool.d/www.conf /etc/php/8.5/fpm/pool.d/www.conf.bak
sudo sed -i 's/^pm\.max_children = 5$/pm.max_children = 10/' /etc/php/8.5/fpm/pool.d/www.conf
sudo php-fpm8.5 -t
sudo systemctl reload php8.5-fpm
sudo php-fpm8.5 -tt 2>&1 | grep -n "max_children"
sudo rm /etc/php/8.5/fpm/pool.d/www.conf.bak
```

【写し（2026-10-24 に注記）】`www.conf` の変更の写しで、正は本番にある。突き合わせるときは、`grep -vE '^\s*(;|$)' /etc/php/8.5/fpm/pool.d/www.conf` の出力で見る。効いている値は、上の `php-fpm8.5 -tt` で見る

`-tt`で実効値が意図した値になっていることを確かめた時点で、`.bak`を戻す理由が消える。冒頭の約束による。

### 判断の理由

- **pool設定は`conf.d/`に別ファイルを置く方式が使えない。** 同じ`[www]`プールを複数ファイルで定義できないため、`www.conf`を直接編集する。7節のsshdや16節（本番向けPHP設定）の`conf.d/99-hardening.ini`とは異なるパターンである
- **`php-fpm8.5 -t`は構文検査、`-tt`は解釈後の設定全体のダンプ。** `sshd -T`や`apt-config dump`と同じ「実効値を見る手段」
- **`.bak`を同じディレクトリに置いても読み込まれない。** includeのパターンが`pool.d/*.conf`のため

**`request_terminate_timeout = 90`を設定している**（2026-09-27に追加）。実測（2026-09-27）：設定する前はコメント行のままで無効であり、**PHPが応答を返さないままでも、このプロセス管理はワーカーを解放しなかった。**

**90秒にした理由**：16節のタイムアウトの順序のうち、**最後の砦にあたる。** Nginxの60秒より長くしているのは、**PHPが最後まで走ってログを書けるようにするためである。** 短くするとこの管理が先にワーカーを終了させ、記録が残らない。

---

## 28. OPcache の実測

`public/`に一時ファイルを置き、`curl`で取得して即削除する方法で測定した（16節の`check.php`と同じ型）。

実測値（2026-08-23）：

| 項目 | 値 |
|---|---|
| used / free | 26.9MB / 100.9MB（既定`memory_consumption=128M`、使用率21%） |
| num_cached_scripts | 833 / 10000 |
| hits / misses | 14217 / 836（ヒット率94.4%） |
| oom_restarts | 0 |

### 判断の理由

- **misses 836とnum_cached_scripts 833がほぼ一致している。** missのほぼ全てが初回コンパイルであり、キャッシュからの追い出しによる再コンパイルが起きていない。よって既定値のままでよい（16節の判断が実測で裏付けられた）
- **OPcacheの128MBは全workerで共有される。** workerを増やしても増えない

---

## 29. bootstrap/cache の権限を締めた

7-3c-2の欠点指摘①（www-dataがグループ書き込みできる状態）を解消した。

```bash
sudo chmod g-w,o-rwx /var/www/portfolio/bootstrap/cache
sudo chmod g-w,o-rwx /var/www/portfolio/bootstrap/cache/*
sudo chmod g-w,o-rwx /var/www/portfolio/bootstrap/cache/.gitignore
```

### 判断の理由

- **bootstrap/cacheとstorageは求められる権限が異なる。** 前者はデプロイ時に`<USER>`が生成しwww-dataは読むだけでよい。後者はwww-dataが実行時に書く（セッション・キャッシュ・ログ）ため、ディレクトリのグループ書き込みを残す
- **chmodだけでは不十分。** `config:cache`のたびにファイルが作り直され、新しいファイルにはumaskに従った権限が付くため。既存ファイルは`chmod`、今後の生成は`umask`の両方が要る（umaskの適用は当初30節に記載したが、後日方針を変更した。詳細は本節末尾を参照）
- **chmodの対象に`*`を使うとドットファイルが漏れる。** `.gitignore`を個別に指定した
- **setgid（`s`）は`g-w`では消えない。** setgidの役割はグループの継承であり、書き込み許可とは別のもの

### 【2026-08-23の記録と、その後の方針転換】

同日、`(umask 027 && php artisan config:cache && php artisan route:cache && php artisan view:cache)`を実行し、`640`のキャッシュファイルを生成した。この事実は記録として残す。

しかしこの方式は継続採用しない。理由は30節に詳細を記載しているため、ここでは要点のみ記す。

- 二本立て（`chmod`と`umask`を対象ごとに使い分ける）は適用漏れを生む。実際に`config:cache`だけをumaskで守り、同じディレクトリの`packages.php` / `services.php`を守り損ねた
- 必要な権限は対象ごとに異なる（`vendor/`はwww-dataが読めなければならず、`bootstrap/cache`は書かせてはならず、`storage/`は書けなければならない）。一律のumaskではこれを表現できない

30節（更新時のデプロイ手順）には、生成後に一括で権限を再適用する方式（`chgrp` / `chmod`）を記載した。

【注記（2026-10-24）】30節のこの方式は、7-4b で廃止した。30節には、7-4b より前の方式の記録として残っている

【7-4b で chmod が不要になった】この節は chmod で bootstrap/cache のグループ書き込みを落としている。7-4b の案B適用により、config.php と routes-v7.php は最初から 640 で作られるようになった。

実測（2026-09-04）：sudo を使わないデプロイの後、bootstrap/cache は次の状態だった。

```
-rw-r----- <USER> www-data  config.php
-rwxr-x--- <USER> www-data  packages.php
-rw-r----- <USER> www-data  routes-v7.php
-rwxr-x--- <USER> www-data  services.php
```

この節が締めた状態（グループは読めるが書けない）が、chmod なしで達成されている。

**【後日の訂正（7-5b）】この継続採用しないという判断は、7-4b以降は逆になっている。** 7-4bでデプロイ時のumask 027を採用したため、**`(umask 027 && ...)`の形は現在の正しい方式である。** 7-4bの際にこの節へ追記された注記は`chmod`についてのみ触れており、**この継続採用しないという記述には及んでいなかった。** 実測（2026-09-23）：手作業の`config:cache`をこの形で実行し、640になることを確認した（23節）。

**この訂正が扱っているのは、判断が逆になったという事実だけである。上に挙げた2つの理由が7-4b以降も成立するかは、検討していない。**

---

## 30. 更新時のデプロイ手順

これまでの記録は初回構築の作業列であり、2回目以降の手順として整理されていなかった。実際に2026-08-23のデプロイで`config:cache`の再実行が漏れ、本番がconfigキャッシュなしで動く状態になった。

### 問題：umaskだけでは守りきれない

当初、`(umask 027 && php artisan config:cache && php artisan route:cache && php artisan view:cache)`という形で`umask 027`のサブシェルを使い、キャッシュ生成コマンドだけを囲んでいた（29節に記録）。

しかし`composer install`は`bootstrap/cache/packages.php`と`services.php`を新規作成するため、それらは`umask 027`の外側で実行され、サーバーの実際のumask（`0002`）に従って`664`（グループ書き込み可）で作られる。29節で締めた穴が、デプロイのたびに再び開いてしまう。

さらに実測により以下が判明した（2026-08-23）：

- サーバーのumaskは`0002`
- `<USER>`のプライマリグループは`<USER>`であり、**www-dataグループには属していない**（2026-10-09 から補助グループとして属する。22節）
- `/var/www/portfolio`以下のディレクトリに**setgidは付いていない**（storageとbootstrap/cacheを除く）

したがって、新規作成されるファイルのグループは`<USER>`になる。

| デプロイ時のumask | 新規ファイル | グループ | www-dataから見ると |
|---|---|---|---|
| 002（現状） | 664 / 775 | `<USER>` | otherとして読める（動くが`o=`の設計に反する） |
| 027 | 640 / 750 | `<USER>` | **otherなので読めない → 500エラー** |

【注記（2026-10-24）】この表の「現状」と、上の「setgidは付いていない」は、2026-08-23 の時点の状態である。7-4b で全ディレクトリに setgid を付け（22節）、新しいファイルのグループは www-data になった（この節の下の【7-4b で方針を変更】）

**`umask 027`を`composer install`まで広げると`vendor/`が読めなくなり本番が停止する。**

### 採用した方針

「作る側を変える（umask）」ではなく「作った後に直す（chgrp / chmod）」に統一する。`umask 027`のサブシェルは廃止する。

理由：

- **二本立ては適用漏れを生む。** 実際に`config:cache`だけをumaskで守り、同じディレクトリの`packages.php` / `services.php`を守り損ねた
- **必要な権限は対象ごとに異なる。** `vendor/`はwww-dataが読めなければならず、`bootstrap/cache`は書かせてはならず、`storage/`は書けなければならない。一律のumaskではこれを表現できない
- 「最後に必ず全体へ再適用する」なら、対象を列挙し忘れる経路が構造的に存在しない

【7-4b で方針を変更】上の判断は、setgid が storage と bootstrap/cache にしか付いていないことを前提にしていた。新規ファイルのグループが `<USER>` になるため、`umask 027` では www-data が `vendor/` を読めなくなり、本番が停止する。

7-4b で、全ディレクトリに setgid を再帰付与した（22節）。グループが www-data を継承するようになったため、`umask 027` でも www-data は読める。「作る側を変える」が成立する前提が、ここで整った。

実測（2026-09-04）：上の手順を sudo なしで実行し、次を確認した。

- トップと `/about` が 200
- nginx が `public/build/assets/` の CSS を直接返す経路も 200
- bootstrap/cache が 640 / 750、グループ www-data
- `public/build/` 配下の34ファイルが 640、グループ www-data
- node_modules（`npm ci` が丸ごと再作成）が `drwxr-s---`
- laravel.log にエラーが増えていない
- `php artisan about --only=cache` で Config / Routes / Views が CACHED

未検証：`umask 027` のもとで composer が新しいファイルを作る場面。このデプロイでは依存が変わらず、composer は `vendor/` を書き直さなかった（`autoload_real.php` の更新日時が変わっていない）。次に依存が変わるデプロイで確認する。誤っていれば www-data が `vendor/` を読めず、サイトが500になる。31節と同じ系統の壊れ方（vendor/ が原因の500）だが、原因は異なる。31節は依存パッケージの欠落であり、ここで想定しているのは権限の誤りである。失敗が静かではないため、先に確かめる必要はないと判断した。

【7-6a】実測（2026-10-04）：依存が変わるデプロイで、この場面が初めて起きた。**誤っていた。** composer が置いた `vendor/` のファイル2615件がグループ `<USER>`・setgid なしになり、www-data が読めず、本番が500になった（Nginx のエラーログで、`vendor/` の autoload の読み込みで止まっていることを確認）。権限のビット（640・750）は設計どおりだった。推測：setgid もグループも引き継いでいないことから、composer は `vendor/` の外でファイルを作ってから移している（composer の内部の動きは確かめていない）。

【訂正（7-6d）】上の推測は誤っていた。Composer 2.9.5 は、zip を `vendor/composer/<乱数>/` の中でシステムの `unzip` で展開し、`rename()` で `vendor/<パッケージ>` へ移す（ソースで確かめた。2026-10-09）。展開も `vendor/` の中で行われる。`unzip` が作ったディレクトリの setgid が落ち、その中に作られたファイルが `<USER>` のグループになった。`<USER>` が www-data に属していると起きない（開発用のコンテナでの実験。2026-10-09）。`unzip` が作ったディレクトリに `chmod` して、この節の `chmod(2)` の制約で setgid が落ちる、という内部の流れは推測である（`unzip` のソースは読んでいない）。対策として `<USER>` を www-data の補助グループに入れた（22節）。

**予測した壊れ方は当たっていた。しかし `deploy.yml` は成功と表示し、人がブラウザで開くまで気づかなかった。** この判断を下した 7-4b の時点では、人がサーバーで `bin/deploy.sh` を実行し、その後にサイトの応答を確かめていた（上の実測 2026-09-04 の記録）。7-4d でデプロイを CI に移したとき、デプロイの後にサイトを見る人がいなくなったが（この節の「スクリプトの設計判断」）、この判断は見直されなかった。

当時は sudo を使い、グループと setgid を付け直して直した（この節の「デプロイの前後に人が行うこと」の手順2の、7-6d より前の形）。根本の対策は 7-6d で行った（22節、この節の手順9）。

なぜ chgrp を無くしたいのか（この判断の理由）：現状の権限再適用は sudo を必要とする。7-4d で CI からデプロイする際、sudo を持つ資格情報を CI に置くことになり、その鍵が漏れれば root が取れる。15節が PHP-FPM を `<USER>` 権限で動かさないと判断した理由（sudo グループ経由で root まで届く）と、同じ連鎖である。

したがって案Bの価値は 7-4d に依存している。CI からデプロイしない判断をするなら、案Bを行う理由は無い。現状の方式（作った後に直す）自体に欠陥は無く、変える理由は sudo の1点だけである。

【注記（2026-10-24）】上の2つの段落の「現状」は、7-4b より前の時点のものである。7-4b からは、権限の再適用は行わず、sudo も使わない（この節の「手順」）

この手順は 7-4b の段階2で `bin/deploy.sh` としてスクリプト化した（その後 7-4d・7-4e で改訂）。現在の内容は以下「手順」以降を参照。

### 手順

デプロイは GitHub の Actions から `Deploy` を手動起動する（詳細はこの節の「GitHub Actions からの起動」「ビルドを CI へ移した」）。`bin/deploy.sh` は CI 専用で、人はサーバーで直接実行しない。CI がビルドした成果物（`public/build/` の中身 + ビルドしたコミットのハッシュ）の tar.gz を標準入力で受け取る。サーバーに Node.js は無く、ビルドはしない（21節）。

`bin/deploy.sh` が行うこと（順に）

1. 標準入力から成果物を受け取り、一時ディレクトリへ展開する
2. 成果物に `build/manifest.json` と `COMMIT` があることを確認する
3. `public/build` が symlink であることを確認する（実体のディレクトリならこの節の移行手順を促して中止）
4. 作業ツリーがクリーンで、`main` ブランチにいることを確認する
5. `git fetch --prune origin`
6. 成果物に同梱されたコミットと `origin/main` が一致することを確認する（不一致なら何も変えずに中止）
7. `git merge --ff-only origin/main`
8. `composer install`（`--no-dev --optimize-autoloader`）
9. `vendor/` のずれ（グループが www-data でない・グループが読めない・setgid の無いディレクトリ）を数え、1件以上なら失敗で終える（直さない）
10. 成果物を `releases/<タイムスタンプ>/` に置き、`public/build` の symlink をそこへ張り替える
11. `config:cache` / `route:cache` / `view:cache`
12. Config / Routes / Views の3つが CACHED であることを確認する
13. 保持する世代（5つ）を超えた古い `releases/` を削除する

権限の再適用は行わない。umask 027 と setgid（22節）により、作られる時点で満たされるためである。`releases/` とその配下も、`/var/www/portfolio` から setgid とグループ（www-data）を継承する。sudo は1つも使わない。

**`vendor/` のずれの検出（7-6d）。** 手順9は、依存が変わるデプロイで本番が500になった件（この節の【7-6a】）を受けて足した。`deploy.yml` は終了コードしか見ないため、ずれをここで失敗として表示する。直す処理を入れないのは、自動で直すと、ずれが起きたこと自体が見えなくなるためである。`find` が失敗したときは、0件と区別できなくならないよう、その場で失敗で終える。

`bin/deploy.sh` を変えたコミットを取り込むデプロイでは、変える前の版が最後まで動き、新しい処理は次のデプロイから効く。全体が `{ }` で囲まれ、`git merge` の前に読み込み終えているためである（この節の「スクリプトの設計判断」）。実測（2026-10-09）：手順9を足したコミットを取り込んだデプロイのログには、手順9の出力が無かった。

手順9で失敗したときの本番の状態：コードは手順7で新しくなり、`vendor/` も手順8で置き換わっている。`public/build` は前の世代のまま、`config:cache` などは作り直されていない（`composer install` は configキャッシュを破棄する。この節の「判断の理由」）。ずれがあれば、www-data が `vendor/` を読めず、サイトは500になっている。直し方は「デプロイの前後に人が行うこと」の手順2で、ずれを0件にしてから同じコミットで `Deploy` をもう一度起動する（依存は入り終わっているため、`composer install` は `vendor/` に新しいファイルを置かず、手順9を通る見込み。確かめていない）。主経路（revert して通常どおりデプロイ）で戻してもよい。作業用ユーザーは www-data に属しており（22節）、古い依存を置き直しても、ずれは起きない見込みである（属した後の依存が変わるデプロイで、ずれ0件を確かめた。2026-10-09）。

この一覧は `bin/deploy.sh` と同じ内容を2箇所に持っている。一覧を消せば重複は消滅するが、bash を読まずに何が起きるか分かる価値を優先し、承知のうえで残している。スクリプトを変更したときは、この一覧も直す必要がある（40節の維持依存の索引に記載）。中身は `bin/deploy.sh` を参照。

【注記（2026-11-03）】公開中のデプロイで、手順7〜11 の間（数秒と見込む。Deploy #30 の `deploy` ジョブ全体は16秒）に訪問者に何が見えうるかは、測っていない。コードからの推測では、手順8 の後は config のキャッシュが無いまま動き、手順11 まではルートのキャッシュが前のまま、手順10 までは `public/build` が前の世代のままになる。ルートや画面の部品を足すコミットでは、その間に404 や表示の崩れがありうる。測っても判断は変わらないため、測らない（人。7-9f、台帳 41-9）

サーバー上で手作業の git 操作（`git pull` / `git merge` / `git checkout`）をしないこと。`bin/deploy.sh` は自身の中で umask 027 を設定し、`git fetch` と `git merge --ff-only` を行う。素の `git pull` はシェルの umask（0002）で動くため、取得したファイルにグループ書き込みが付く（通常ファイルは `0666 & ~0002` = 664、ディレクトリと実行可能ファイルは `0777 & ~0002` = 775）。ビルド成果物を前の世代に戻すときは `bin/rollback.sh` を使う（「失敗したときの巻き戻し」）。

実測（2026-09-05）：`bin/deploy.sh` をサーバーへ初めて取得したとき、`(umask 027 && git pull --ff-only)` で引いたため 750（`-rwxr-x---`）になった。

### デプロイの前後に人が行うこと（7-6a・7-6d）

依存が変わるデプロイで本番が500になった（2026-10-04。この節の【7-6a】）のを受けて、7-6a で3つの暫定の手順を置いた。7-6d で根本の対策（22節）と `bin/deploy.sh` の検出（この節の手順9）が済んだため、見直した（2026-10-09）。**この小見出しの旧名は「暫定の手順（7-6a）」である。** `bin/deploy.sh` が手順9で失敗したときに出す案内は、旧名とその手順2を指している。番号は旧名のときと変えていない。

1. **常設の決まり：依存が変わるコミットは、他の変更と混ぜずに単独でデプロイする。** デプロイの前に、本番の現在のコミットを控え（この節の「失敗したときの巻き戻し」）、`main` までの間に**依存が変わるコミット**（`composer.lock` または `package-lock.json` が変わるもの）が挟まっていないかを確かめる。挟まっていれば、**それを先に単独でデプロイする。** 理由：1回のデプロイに複数の変更が入ると、本番で壊れたときに原因を絞り込めない。2026-10-04 の500では、7-6a の変更と依存の更新のどちらが原因かを、ログで切り分ける必要があった。`vendor/` のグループの問題に限らない決まりのため、7-6d で暫定から外した。**例外：手順書と台帳（`docs/`）だけを変えるコミットは、依存の更新と一緒にデプロイしてよい。** 単独でデプロイする目的は、壊れたときに原因を1つに絞ることである。`docs/` はアプリの動作に関わらないため、原因の切り分けを難しくしない。初めて適用したのは 2026-10-17（手順書だけのコミットと、`symfony/http-foundation`・`symfony/yaml` の更新を一緒にデプロイした）
2. **`bin/deploy.sh` の検出（手順9）で失敗したときの直し方。** `Deploy` が失敗と表示され、ログに `vendor/` のずれの件数とパスが出たときに、人が SSH で入って次を行う。グループ・グループの読み取り権（ディレクトリは辿る権限も）・setgid の3つを直し、検出と同じ式で0件を確かめる。0件になったら、同じコミットで `Deploy` をもう一度起動する

   ```bash
   chgrp -R www-data /var/www/portfolio/vendor
   chmod -R g+rX /var/www/portfolio/vendor
   find /var/www/portfolio/vendor -type d ! -perm -g+s -exec chmod g+s {} +
   find /var/www/portfolio/vendor \( ! -group www-data -o ! -perm -g+r -o -type d ! -perm -g+s \) -print | wc -l; echo "find の終了コード: ${PIPESTATUS[0]}"
   ```

   最後の行の期待は `0` と `find の終了コード: 0`。終了コードが0でなければ、`0` は数えられなかったことを意味する（パスを付けずに別のディレクトリで実行して、`find` が失敗しても `wc -l` が `0` を出した。実測 2026-10-07）。setgid は、グループを変えた後に付ける（順序を逆にしない）。**sudo を使わない形にしたのは、作業用ユーザーが `vendor/` の所有者で、www-data に属している（22節）ためである。** 実測（2026-10-09）：ずれの無い `vendor/` に対して、上の3つの直すコマンドを sudo なしで実行し、どれもエラーなしで終わった。最後の行は `0` と `find の終了コード: 0` だった。**ずれがある状態で直せるかは、確かめていない。** `Operation not permitted` で止まったときは、上の3行の先頭に `sudo` を付けて実行する。直す操作は `bin/deploy.sh` や CI からは行わない（自動で直すと、ずれが起きたこと自体が見えなくなる。この節の手順9の説明）
3. **デプロイの後**は、ブラウザでトップを開いて表示されることを確かめる。`deploy.yml` は終了コードしか見ないため（この節の「GitHub Actions からの起動（7-4d）」の判定できる範囲）

**見直しの条件**：手順1は常設の決まりのため、見直しの条件を置かない。手順2は、`bin/deploy.sh` の検出（手順9）を変えたときに合わせて直す。手順3は、41-5 で `deploy.yml` に応答確認を足したら見直す。

【注記（2026-10-31）】7-9c で `deploy.yml` に応答確認（`verify` ジョブ）を足し、手順3 を見直した。**手順3 は残す。** `verify` は手順3 に足す仕組みで、置き換えない（この節の「デプロイの後の応答確認（7-9c）」）

【追記（2026-11-04）】7-9g で、手順3 では、ブラウザのコンソールに CSP のエラーが出ていないことも見ることにした（人）。ブラウザで CSP の違反を拾う仕組みは CI に入れないと決めたため（`docs/development.md` の6節、台帳 41-9）

【追記（2026-11-04）】7-9g で、条件つきの確かめを1つ足した（人）。**依存、問い合わせ、メールの処理を変えたデプロイの後は、問い合わせを1通送り、届くことを見る。** テストは開発の依存（`require-dev` あり）で動き、CI の本番と同じ依存での表示の確認は8つのページを開くだけなので、問い合わせの送信やメールの組み立てのように、ページを開くだけでは通らない処理が、本番の依存でだけ壊れても気づけないため（31節の型。`docs/development.md` の6節の「見ていないもの」）。毎月17日の点検の1通（40節）とあわせて、この穴を埋める

### GitHub Actions からの起動（7-4d）

デプロイの起動が、人がサーバーに入って実行する形から、GitHub の Actions 画面で `Deploy` ワークフロー（`.github/workflows/deploy.yml`）を手動起動する形に変わった。

`deploy.yml` は `ci.yml` と書き方を揃えている。ステップに `name:` を付けず、説明は直前の日本語コメントで書く。`ci.yml` の既存のステップに `name:` が1つも無いところへ、新しいワークフローだけ `name:` を付けると不揃いになるため、この方針をそのまま踏襲した。

**起動経路**

- 通常：GitHub の Actions で `Deploy` を手動起動する。`build` ジョブがビルドし、`deploy` ジョブが成果物を tar にして CI 専用の鍵で ssh の標準入力へ流す。サーバー側では `bin/deploy.sh` が動く。ワークフローが送る文字列は `authorized_keys` の `command=` により無視される。
- 緊急：`bin/deploy.sh` は CI から tar を受け取る前提なので、人が単体で実行することはできない。GitHub に到達できないときや、直前の状態へ戻したいときは、この節の「失敗したときの巻き戻し」による。

**起動する人が確認すること**

`deploy.yml` は `workflow_dispatch`（手動起動）のみで、CI が緑かどうかを機械的には見ない。`ci.yml` に `deploy` ジョブを足して `needs:` で結ぶこともできるが、それは「毎回走る CI」と「押したときだけ走るデプロイ」を1つのファイルに同居させ、条件分岐を持ち込むことになる。分岐を避けるためにファイルを分けた。かわりに、**起動する人が CI の緑を確認してから押す**。これを手順とする。

【追記（2026-12-17）】**この手順から一度外れた。** 2026-12-17 に、CI が赤（run #225）のまま `cd440cf`（Composer の依存の更新。40節の依存の更新の方針の【追記（2026-12-17）】）をデプロイした（人の判断）。赤だったのは `npm audit --audit-level=critical` の段だけで、原因は `cd440cf` と関係の無い `vite` の勧告だった（2026-12-16 に出た）。その段より後の段（ビルド・テスト・本番と同じ依存での表示）は CI で飛ばされたが、同じコミットで手元の開発環境で動かし、通してあった。`vite` を先に直して緑にすると、2つの依存の変更を1回でデプロイすることになる（`bin/deploy.sh` は `origin/main` の先頭を取り込むので、片方だけは出せない）。依存の変更を1回に1つにし、壊れたときに原因を分けられるよう、この形を選んだ（下の「デプロイの前後に人が行うこと」の手順1）。`build`・`deploy`・`verify` はどれも緑だった。

あわせて、このデプロイの前の本番は `5afe3ed`（2026-11-05）で、直前の `main` の `5577cae` ではなかった。そのため、このデプロイには 2026-12-01 の点検の分（`cross-spawn` の `package-lock.json` の6行と、`composer.json` の外す設定の足し・消し）と文書のコミットも入った。アプリのコードの変更は無かった（この節の「失敗したときの巻き戻し」の、1回のデプロイで取り込まれるコミットは1件とは限らない、の例）

**多重起動を防いでいる**

`deploy.yml` は同時に2つ走らないようにしてある（`concurrency`）。2つのデプロイが重なると、`git merge` と `composer install` と symlink の張り替えが交錯し、どの世代がどのコードに対応しているか分からなくなる。走っている途中のデプロイは止めず、後から来たものを待たせる設定にしている（途中で止めるほうが危険なため）。

【7-4e】この段落はかつて `npm ci` が `node_modules` を削除してから入れ直すことを重なりの理由として挙げていた。7-4e でビルドが CI へ移り、サーバーでは `npm` を実行しなくなったため、理由を上のとおり書き換えた。

**判定できる範囲**

`deploy.yml` が確認するのは `bin/deploy.sh` の終了コードまでで、サイトが実際に表示できることは含まない。理由はこの節の「スクリプトの設計判断」にある応答確認の扱いと同じで、Basic 認証の資格情報を CI に持たせないためである。7-9 で認証を撤去したあとに応答確認を `deploy.yml` へ足す（41-5）。

【注記（2026-10-31）】7-9c で Basic 認証を撤去し、`deploy.yml` に `verify` ジョブを足した（`4345fac`）。今の `deploy.yml` は、`bin/deploy.sh` の終了コードに加えて、公開の URL の6つのパスが `200` を返すことを外から見る。表示の中身や、作品・開発ログの詳細のページは見ない（この節の「デプロイの後の応答確認（7-9c）」）

【注記（2026-11-04）】7-9g で、引くパスを8つにした（作品と開発ログの詳細を1件ずつ足した。`36b3af0`）。この節の「デプロイの後の応答確認（7-9c）」の【注記（2026-11-04）】

**鍵ごとに操作を絞る**

- CI 専用の鍵を1本追加し、サーバーの `~/.ssh/authorized_keys` でその行の先頭に `restrict,command="/var/www/portfolio/bin/deploy.sh"` を置いた。作業用の鍵はそのまま残っている。
  - 【写し（2026-10-24 に注記）】この行の先頭は、本番の `authorized_keys` の写しで、正は本番にある。突き合わせるときは、`cat ~/.ssh/authorized_keys` の出力の、CI の鍵の行の先頭と比べる
- `command=` は、その鍵が認証に使われるたびに指定コマンドを実行し、**利用者が与えたコマンドは無視する**（`sshd(8)`）。無視されたコマンドは `SSH_ORIGINAL_COMMAND` から読めるだけで、`bin/deploy.sh` はそれを参照しない。
- `restrict` は、ポート転送・エージェント転送・X11 転送を無効にし、擬似端末の割り当てと `~/.ssh/rc` の実行も無効にする（`sshd(8)`）。
- 専用ユーザーを作らなかった。`sshd_config` に `AllowUsers` があり（7節）、ユーザーを増やすとそこに手が入る。さらに 22節のグループと setgid の設計にも影響し、7-4b で3本消した維持依存（40節）を増やす方向になる。`command=` は鍵ごとに効くので、ユーザーを分けなくても操作を限定できる。
- 絞る軸が違う。専用ユーザーは「触れるファイルの範囲」を絞り、`command=` は「実行できる操作」を絞る。この用途では後者のほうが絞りが強い。

**この方式が守らないもの**

`command=` が固定するのは**実行するファイルのパス**であって、そのファイルの中身ではない。`bin/deploy.sh` はリポジトリ内のファイルで、`git fetch` と `git merge --ff-only` でリポジトリの新しいコミットを取り込む。

- `main` に `bin/deploy.sh` を書き換えたコミットが入れば、次のデプロイでそれが本番で走る。
- `bin/deploy.sh` を書き換えなくても、`composer.json` の `scripts` はサーバー上の `composer install` で走り、PHP のコードそのものは php-fpm が実行する。いずれもリポジトリの中身で決まる。
- したがって、**`main` に書き込める者は、実質的に本番サーバーで任意のコードを実行できる**。これは設定ミスではなく、リポジトリの内容をサーバーで実行するという自動デプロイの構造そのものから来る。防御線はサーバーの入口ではなく、`main` に何が入るかに移る。
- `command=` が実際に守るのは、**鍵が漏れたときに、リポジトリを経由せず直接サーバーを操作されること**。

【7-4e】ビルド（`npm ci` / `npm run build`）はサーバーから CI へ移った。他人が書いたビルドツールのコードは、鍵を持たない `build` ジョブの使い捨てマシンだけで走る。サーバーでまだリポジトリ由来のコードが走るのは `composer install`（`composer.json` の `scripts`）と PHP 本体である。上の結論は変わらない。

**ブランチ保護（7-4g）**

上の「防御線は `main` に何が入るかに移る」という結論を受け、`main` への書き込みに Rulesets（Classic branch protection ではない）でルールを設定した。開発者が GitHub の Web UI で設定した内容であり、この文書やリポジトリの中からは確認できない。実測（2026-09-15）：

| 欄 | 値 |
| --- | --- |
| 仕組み | Rulesets |
| Target branches | Default branch |
| ルール | Restrict deletions／Require linear history／Block force pushes |
| Bypass list | 空 |
| Enforcement status | Active |

**CI が緑であることを必須にする設定（Require status checks to pass）は入れなかった。** この設定は「まず別の ref へ push し、そこで検査が通る」ことを求める。つまり `main` への直接 push ができなくなり、作業用ブランチを経る運用に変わる。その代償に対して、得られるものが釣り合わなかった。デプロイは手動起動で、この節の「GitHub Actions からの起動」のとおり、起動する人が CI の緑を確認してから押す。`main` が赤くても直ちに本番には出ない。防げるのは「`main` が赤い状態になること」で、これは巻き戻し先としての `main` の信頼に関わるが、現時点では代償の方が大きいと判断した。

再検討すべき条件：

| 条件 | 何が変わるか |
| --- | --- |
| 作業する人が増えたとき | 「自分が気をつける」が成り立たなくなる |
| 作業用ブランチを使う運用に変わったとき | 代償が消える。そのとき入れればよい |
| `main` が赤いまま放置される事態が実際に起きたとき | 効果の側。想定が外れたことになる |

**秘密の置き場所**

- GitHub のリポジトリ secrets に4つ：`SSH_PRIVATE_KEY` / `SSH_HOST` / `SSH_USER` / `SSH_KNOWN_HOSTS`。Basic 認証の資格情報は置いていない。
- 後ろ3つは秘密ではない。secrets に入れたのは、この文書が接続先とユーザー名を伏せている方針とワークフローの記述を揃えるためで、**秘匿が目的ではない**（公開しているドメインを DNS で引けば接続先は分かる）。
- 秘密鍵は**開発機で生成**し、サーバーには公開鍵だけを置いた。**サーバー上に秘密鍵は存在しない**。サーバーで生成すると、GitHub へ運ぶために秘密鍵を画面へ出力する操作が避けられなくなる。
- ワークフローでは `${{ secrets.X }}` を `run:` に直接展開せず `env:` を経由する。`${{ }}` はシェルの実行前にスクリプト本文へ文字列展開されるため、複数行の秘密鍵を直接置くとスクリプトの構造が壊れる。

**デプロイ用の秘密鍵を失った・漏れたときの戻し方（2026-11-06 に足した。7-10a）**

**この手順は、まだ一度も実行していない。** 鍵を作ったとき（7-4d）のことで、この節に記録があるのは、鍵を開発機で作り、サーバーには公開鍵だけを置いたこと（上の「秘密の置き場所」）と、`authorized_keys` の行の先頭の形（上の「鍵ごとに操作を絞る」）だけである。**鍵を作ったコマンド、鍵の種類、作った後に開発機の秘密鍵のファイルをどう扱ったかは、この文書に記録が無い。** そのため、コマンドは書かず、流れだけを書く。

2つの場合を分ける。

- **失った**（GitHub の secrets から消えた、など）：漏れてはいないので、古い鍵の行は、新しい鍵でデプロイが通ってから消す
- **漏れた**（漏れた疑いがある）：**最初に、サーバーの `~/.ssh/authorized_keys` から CI の鍵の古い行を消す。** 漏れた鍵での接続を先に止めるため。消してから新しい鍵を置くまでは、`Deploy` は失敗する

流れ（サーバーへは作業用の鍵で入る）：

1. 漏れた場合だけ：サーバーの `~/.ssh/authorized_keys` から、CI の鍵の古い行を消す。作業用の鍵の行は残す
2. 開発機で新しい鍵の組を作る。サーバーでは作らない（上の「秘密の置き場所」の理由）。種類と形は、今の CI の鍵と同じにする。今の鍵の種類は記録が無いため、本番の `authorized_keys` の CI の鍵の行で、先頭の `restrict,command=…` の後に書かれている種類の名前を見る（`sshd(8)` の AUTHORIZED_KEYS FILE FORMAT：オプション、鍵の種類、鍵、コメントの順）。パスフレーズは付けない（CI が人の手を介さずに使うため。2節の作業用の鍵とは扱いが違う）。今の鍵にパスフレーズが無いことは、GitHub の secrets にパスフレーズの欄が無いことからの推測で、確かめていない。
3. サーバーの `~/.ssh/authorized_keys` に、新しい公開鍵の行を足す。行の先頭は、今の行と同じ `restrict,command="/var/www/portfolio/bin/deploy.sh"` にする（上の「鍵ごとに操作を絞る」の写し）
4. GitHub のリポジトリ secrets の `SSH_PRIVATE_KEY` を、新しい秘密鍵に差し替える。ほかの3つ（`SSH_HOST`・`SSH_USER`・`SSH_KNOWN_HOSTS`）は、サーバーが変わらなければそのまま
5. CI の緑を確かめてから `Deploy` を1回動かし、`build`・`deploy`・`verify` の3つが緑になることを見る（上の「起動する人が確認すること」）
6. 失った場合だけ：ここで、`authorized_keys` から CI の鍵の古い行を消す
7. 開発機に残った新しい秘密鍵のファイルを消す。作ったとき（7-4d）にどう扱ったかは記録が無く、消す扱いは 2026-11-06 に決めた（7-10a）

**`bin/` の権限が崩れていた件**

7-4b で手作業の `git pull` をしたとき、`bin/` と `bin/deploy.sh` に `umask 0002` 由来のグループ書き込み権が付いていた（`bin/` が 2775、`bin/deploy.sh` が 775）。`command=` がこのファイルを指すことになり、php-fpm のワーカー（www-data）が `command=` の対象を書き換えられる状態だったため、7-4d で `bin/` を 2750、`bin/deploy.sh` を 750 に直した。

あわせて記録する制約：`chmod` で setgid を付けるには権限が要る。`chmod(2)` に「呼び出しプロセスが特権を持たず、ファイルのグループがプロセスの実効グループ ID または補助グループ ID のいずれとも一致しない場合、S_ISGID ビットはオフにされるが、これはエラーの返却を引き起こさない」とある。作業用ユーザーは www-data グループに属していない（22節）ため、`sudo` なしで `chmod 2750` を実行すると **setgid が黙って落ちる**。22節の setgid 付与で `sudo find ...` を使っているのはこの制約による。2026-10-09 から作業用ユーザーは www-data の補助グループに属するため（22節）、作業用ユーザーにはこの制約が当てはまらなくなった。制約そのものは、依存が変わるデプロイで `vendor/` のグループがずれた原因の説明として残す（この節の【7-6a】の訂正）。

実測（2026-09-14）：7-4e で新設した `bin/rollback.sh` も、何もしなくても `bin/deploy.sh` と同じ 750（`-rwxr-x---`、所有者・グループは `<USER>:www-data`）になっていた。**違っていないことが要点である。** 22節の setgid とデプロイ時の `umask 027` により、新しく作られるファイルが作られる時点で正しい権限になるという設計が、新規ファイルにもそのまま効いている実例にあたる。

**実測（段階1）**

| 確認 | 結果 |
| --- | --- |
| 送ったコマンドが無視されるか | 送った文字列は実行されず、`bin/deploy.sh` が完走、終了コード 0 |
| 擬似端末なしで `bin/deploy.sh` が通るか | 通った（`restrict` により PTY なし。それまでは対話シェルから実行していた） |
| ポート転送が拒否されるか | リモート転送の要求が拒否され、終了コード 255 |
| エージェント転送・X11・`~/.ssh/rc` | 個別には未実測（`sshd(8)` の記述による） |

### ビルドを CI へ移した（7-4e）

**なぜ移したか。** それまで `bin/deploy.sh` はサーバー上で `npm ci` と `npm run build` を実行していた。これは**他人が書いたコード（npm 依存とビルドツール）を本番サーバーで実行している**ということだった。7-4e で、ビルドを使い捨ての CI マシンへ移し、サーバーへは成果物だけを送る。あわせて `engines` の宣言（`^24`）と本番の Node（apt の 22）の食い違いも、Node がサーバーから無くなることで解消する（21節）。Node.js の実際の削除は、この方式が本番で成功したことを確認してから別手順で行う。

【注記（2026-10-24）】Node.js の削除は済んだ（21節。2026-09-10）

**ワークフローを2つのジョブに分けた。** GitHub ホストのランナーは、ジョブごとに新しい仮想マシンを立て、ジョブが終わると壊す（GitHub Docs。ジョブは互いにネットワーク的にも隔離される）。1つのジョブのステップはすべて同じマシンで動く。`deploy.yml` にビルドをそのまま足すと、`npm ci` が実行する他人のコードと秘密鍵が同じマシンに同居し、他人のコードが後続ステップの入力を差し替えたり、鍵が置かれるのを待ったりできる。ジョブを分ければ、他人のコードが動くマシンと、鍵があるマシンが別になる。

【注記（2026-10-24）】上の「GitHub Docs」の出典は、URL と取得した日が記録されていない

- `build` ジョブ：secrets を使わない。`npm ci` / `npm run build` を実行し、`public/build/` の中身と、ビルドしたコミットのハッシュ（`COMMIT`）を artifact にする。
- `deploy` ジョブ：secrets を使う。artifact を取得し、`npm` は一切動かさず、tar にして ssh の標準入力へ流すだけ。**成果物を実行しない**ので、汚染された成果物が鍵を盗む経路にはならない。

**secrets を持つジョブに、初めて他人のコードが入る。** ジョブ間でファイルを渡す手段は artifact しかなく、`deploy` ジョブは `actions/download-artifact`（サードパーティの action）を使う。7-4d までの「secrets を持つジョブには自分たちが書いたシェル以外を置かない」という原則を、ここで一段緩めた。緩めた範囲は「同一ワークフロー内での artifact の受け取り」に限る。

**成果物とコードの照合。** `build` ジョブは成果物に、ビルドしたコミットのハッシュを `COMMIT` として同梱する。サーバーは `git fetch` のあと、取り込もうとしている `origin/main` と `COMMIT` を突き合わせ、一致しなければ**何も変更せずに中止する**。`git pull` を `git fetch` と `git merge --ff-only` に分けたのはこのため。ビルドの後に `main` へ別のコミットが入っていた場合、古い成果物で新しいコードを動かしてしまうのを防ぐ。

**成果物の配置。** `public/build` は symlink で、`releases/<タイムスタンプ>/build` を指す。`ln -sfn` で新しい symlink を `public/build.new` として作り、`mv -T` で `public/build` へ被せる（`rename(2)` は不可分なので、切り替えの瞬間に中途半端な状態が見えない）。`releases/` は5世代を保持し、古いものから消す。`releases/` はリポジトリの中に置き、`.gitignore` に入れてある。

**成果物の信頼。** 成果物は CI が作る。CI のワークフロー定義（`build` ジョブの中身）と、そこで動く action・npm 依存を信頼している、ということをここに記録しておく。`COMMIT` の照合が保証するのは「成果物と、サーバーが取り込むコードが同じコミット由来である」ことだけで、成果物の中身が正しいことは保証しない。

### 配置方式について

リリースディレクトリ方式（PHP のコードごと世代で切り替える）を採らず、単一のディレクトリをその場で更新する。理由は、opcache の扱い・nginx の `root`・setgid の権限モデルに広く手を入れることになり、規模に見合わないため。7-4e でビルド成果物だけは世代で持つが、これは `public/build` に限った例外である。PHP のコードは `public/build` に含まれないため、opcache・`root`・権限モデルのいずれにも影響しない。

（この判断について、当初検討した経緯の記録は残っていない。上はいま改めて成り立つ理由を書いたものである。）

### 既存サーバーの移行（`public/build` を symlink にする）

サーバーを新規に構築する場合は不要。7-4e より前から動いているサーバーでは、`public/build` が実体のディレクトリなので、`bin/deploy.sh` は「配置の確認」で止まる。一度だけ次を行う。

```bash
cd /var/www/portfolio
(umask 027 \
  && stamp="$(date -u +%Y%m%d-%H%M%S)" \
  && mkdir -p "releases/${stamp}" \
  && cp -R public/build "releases/${stamp}/build" \
  && rm -rf public/build \
  && ln -s "../releases/${stamp}/build" public/build)
readlink public/build   # ../releases/<タイムスタンプ>/build と出れば成功
```

- 世代のディレクトリ名は `YYYYMMDD-HHMMSS` 形式でなければならない。一覧の並び（`bin/rollback.sh`）と古い世代の掃除（`bin/deploy.sh`）が、名前の辞書順を時系列順として使っているため（詳細はこの節「スクリプトの設計判断」）。名前を人が決めず `date` に任せているのはこのため。
- この方法で作った世代には `COMMIT` ファイルが無いので、`bin/rollback.sh` の一覧では「コミット不明」と表示される。これは正常。以降のデプロイで作られる世代にはコミットのハッシュが記録される。
- `rm -rf public/build` の後・`ln -s` の前で失敗すると `public/build` が無い状態になる。中身は `releases/` 下のタイムスタンプのディレクトリ（`ls -1 releases/` で分かる）にコピー済みなので、`ln -s ../releases/<そのタイムスタンプ>/build public/build` を手で実行すれば復帰する。

以後は `bin/deploy.sh` が世代を積んでいく。移行で作った世代は、5世代を超えた時点で自動的に消える。

### 既知の挙動：realpath キャッシュ

PHP-FPM の各ワーカーは、解決したパスを `realpath_cache_ttl`（既定120秒）の間キャッシュする。symlink を張り替えた直後、キャッシュが切れるまでの間は、ワーカーによって古い世代の `public/build/` を読むことがある。古い世代のファイルは消さずに残してあるので**ファイルは存在し**、キャッシュが切れれば新しい方に切り替わる。**壊れるのではなく、切り替わりが遅れる。** nginx が `public/build/` 配下の静的ファイルを直接返す経路は PHP を通らないため、この遅れの影響を受けない。

### スクリプトの設計判断

**失敗の判定が、人の目から終了コードへ移る。**

手で流すときは、人が画面を見て各工程の結果を判断していた。スクリプトにすると、判断するのは終了コードになる。7-4d で CI から呼ぶときには、画面を見る人がいない。

終了コードは、複数の工程の結果を1つの数字に畳む。**既定の畳み方は「最後のコマンドの結果」であり、途中の失敗を見ていない。** 37節の実測（deploy hook が失敗しても certbot の終了コードは 0）と同じ形である。

以下は、それを踏まえた設計である。

| 書いたこと | 理由 |
| --- | --- |
| `set -euo pipefail` | 途中のどれか1つが失敗したら、そこで止めてその終了コードを返す。畳み方を「最後のコマンド」から「最初の失敗」へ変える。pipefail はパイプの途中の失敗を拾うため |
| 全体を `{ }` で囲む | `git merge` がこのファイル自身を書き換えても、bash が読み進める途中で内容が変わらないようにするため。bash は `{ }` の中を先に読み切ってから実行する。囲む代償はゼロで、囲まない場合の代償はデプロイが壊れることなので、真偽を検証せず広いほうへ倒した（16節・39節と同じ非対称の判断） |
| `git fetch` と `git merge --ff-only` に分ける（`git pull` を使わない） | (1) `fetch` して `origin/main` を成果物のコミットと照合してから `merge` する。取り込む前に「成果物と同じコミットか」を確かめられる。(2) 素の `git pull` は、サーバー側とリモートが分岐しているとマージを作る。サーバーではコミットしない約束だが、その約束が破れたときに黙ってマージするのではなく止める。前提を仮定ではなく強制にする |
| 標準入力を最初に読み切る | 送り手（CI 側の `tar czf - \| ssh`）は、こちらが読み終えるまでブロックする。他の工程より先に `tar xzf -` で受け切る |
| 作業ツリーのクリーン確認と `main` ブランチの確認 | サーバー上で手作業の編集や診断用ファイルの置き忘れ、あるいは detached HEAD の状態があると、`git merge` が失敗するか、意図しない状態でデプロイする。実際に一時ファイルを置く場面が繰り返し発生している<br>【注記（2026-10-24）】この「繰り返し発生している」は、2026-09-10 の時点の記載である |
| 成果物のコミットと `origin/main` の照合 | 一致しなければ**何も変更せずに中止**する。ビルドの後に `main` へ別のコミットが入った場合に、古い成果物で新しいコードを動かすのを防ぐ |
| symlink の張り替えは `ln -sfn` + `mv -T` | 新しい symlink を別名（`public/build.new`）で作ってから `mv -T` で被せる。`rename(2)` が不可分なので、切り替えの瞬間に壊れた状態が見えない |
| 世代の掃除は新しい世代へ切り替えた後 | `bin/deploy.sh` は必ず新世代へ symlink を張り替えてから掃除する。掃除が消すのは常に「6番目以降に古い」世代なので、現在使われている世代（＝最新）を消すことはない |
| 古い世代の掃除は best-effort にする | 掃除はデプロイが完了したあとに走る。ここで失敗しても、デプロイそのものは成功している。終了コードが表すべきなのは「デプロイが成功したか」であって「後始末まで完璧だったか」ではない。畳み方を間違えると判定が実態とずれる。掃除のパイプラインを `if !` の条件に置き、失敗しても `set -e` で止めず、標準エラーへ報告だけする |
| 世代のディレクトリ名は `YYYYMMDD-HHMMSS` 形式に揃える | 一覧の並び（`bin/rollback.sh`）と古い世代の掃除（`bin/deploy.sh`）は、`sort` による名前の辞書順を時系列順として使っている。形式に合わない名前が1つでも混ざると、並びが崩れて古い世代が新しいと判定される。名前を作る経路は `bin/deploy.sh` と移行手順の2つだけなので、両方を形式に揃えることで前提を保つ。実際、移行手順が `releases/initial` という名前を使っていたため、本番で最古の世代が先頭に並んだ（`i` は `2` より後ろ） |
| Config / Routes / Views の CACHED 判定 | 「artisan が終了した」と「キャッシュができた」は別。終了コードに乗せる。NOT CACHED の行も文字列として CACHED を含むため、正規表現は行末まで固定している。`--no-ansi` は色の制御文字で判定が壊れるのを防ぐ |
| サイトの応答確認を含めない | 「このスクリプトの成功」と「サイトの動作」は別である。37節が certbot の終了コードを信じず、サーバーが提示する証明書を外から観測する形にしたのと同じ分離。加えて Basic 認証の資格情報を CI に持たせたくない。応答確認は 7-9 で認証を撤去した後に設計する |
| 自動で巻き戻さない | 巻き戻しの仕組みは、それ自体が失敗する経路を新しく作る。復旧の仕組みが壊れていると、壊れたことに気づけない（37節と同じ判断） |

【7-4d】上の「サイトの応答確認を含めない」は、CI から起動する `deploy.yml` にもそのまま適用した。`deploy.yml` が確認するのは `bin/deploy.sh` の終了コードまでである。詳細はこの節の「GitHub Actions からの起動（7-4d）」。

【注記（2026-10-31）】`bin/deploy.sh` が応答確認を含めないことは、今も変わらない。応答確認は、7-9c で `deploy.yml` の別のジョブ（`verify`）として足し、外から行う形にした。上の表の「Basic 認証の資格情報を CI に持たせたくない」は、認証を撤去したので当たらなくなった（この節の「デプロイの後の応答確認（7-9c）」）

### 失敗したときの巻き戻し

デプロイが途中で止まっても、自動では巻き戻らない（理由は上の「スクリプトの設計判断」を参照）。`bin/deploy.sh` が手順7（`git merge`）より前に止まれば、本番は何も変わっていない。手順7から手順10（symlink の張り替え）の前までに止まった場合（手順9の検出で止まった場合を含む）は、コードは新しく、手順8を過ぎていれば `vendor/` も新しい。`public/build` は前の世代のまま、キャッシュは作り直されていない（configキャッシュは `composer install` で破棄されている）。新しいコードが前の資産とキャッシュで動く状態で、`vendor/` にずれがあればサイトは500になる（手順9で止まった場合の直し方は、この節の「デプロイの前後に人が行うこと」の手順2）。symlink を張り替えた後・キャッシュ生成の途中で止まった場合は、新しいコードに古い（または一部だけ新しい）キャッシュが載る状態になりうる。手で戻す経路は次のとおり。

**主経路：revert して、通常どおりデプロイする**

GitHub 側で問題のコミットを revert して push し、CI が緑になったら Actions から `Deploy` を起動する。サーバーが常に `origin/main` を追うという性質が保たれるため、通常のデプロイがそのまま巻き戻しになる。**原則としてこちらを使う。**

**ビルド成果物だけを前の世代へ戻す：`bin/rollback.sh`**

直前のデプロイでフロントの見た目が壊れた（PHP のコードは変えていない）、あるいは主経路を待てないときに使う。人がサーバーに入って実行する。

- `./bin/rollback.sh` … 保持している世代を、それぞれどのコミットのものかとあわせて一覧表示する
- `./bin/rollback.sh <世代>` … `public/build` をその世代へ張り替え、キャッシュを作り直す

`bin/rollback.sh` が戻すのは `public/build`（ビルド成果物）だけである。**PHP のコードは戻らない。**

**PHP のコードごと戻す**

コードに問題があり、主経路も待てないとき。Node は不要。

```bash
cd /var/www/portfolio
git log --oneline -5
git checkout <戻す先のコミット>
(umask 027 && composer install --no-dev --optimize-autoloader --no-interaction \
  && php artisan config:cache && php artisan route:cache && php artisan view:cache)
./bin/rollback.sh <その頃の世代>   # 資産もその頃のものに合わせる場合
```

`git checkout` で detached HEAD になる。次の通常デプロイは `bin/deploy.sh` が `main` にいることを確認するため、この状態では動かない。復帰するときは `git checkout main` してから、Actions で `Deploy` を起動する。`git reset --hard` は使わない（次の `git merge --ff-only` が最新まで早送りして巻き戻しを取り消す）。

**この節に書かれている主経路（revertしてデプロイし直す）は、一度も実行していない**（41-7）。**手順が書かれていることは、使えることの証明ではない。** 3節の方針に照らすと、この備えは「確認済み」の水準に達していない。確認するには壊れたデプロイを1回行う必要があるため、現時点では行わないと決めた。

**1回のデプロイで取り込まれるコミットは、1件とは限らない。** デプロイは`git merge --ff-only`で取り込むため、**前回のデプロイ以降に積んだコミットがすべて入る。** 実測（2026-09-26）：本番のHEADが数枚前のカードのコミットだったため、その後に積んだ文書の変更と、当日の修正がまとめて入った。

**したがって、デプロイ後に問題が出たとき、原因が直前のコミットだとは限らない。** デプロイの前に、**本番の現在のコミットを記録しておくこと**（`git log --oneline -3`）。

**あわせて、`git status --short`が空であることも確認すること。** 追跡しているファイルに変更があると、`git merge --ff-only`がその段階で失敗する。実測（2026-09-26）：空であることを確認してからデプロイし、成功した。

### 判断の理由

- **`composer install`はconfigキャッシュを破棄する。** 実験で確認済み（`config:cache`実行後に`composer install --no-dev --optimize-autoloader`を流すと`bootstrap/cache/config.php`が消え、`packages.php`と`services.php`は再生成され、`routes-v7.php`は残る）。したがって`composer install`→`config:cache`の順序が必須
  - 【注記（2026-10-24）】この実験を行った日と場所は記録されていない
- **忘れたときの現れ方が、`config.php`と`routes-v7.php`で違う。** `config.php`は`composer install`で消えるため、`config:cache`を忘れると設定が効かず、変化として気づける。一方`routes-v7.php`は残るため、ルート定義を変更しても`route:cache`を忘れると、古いルートが正常に応答し続ける。誤りが動作として現れない

【以下は 7-4b より前の方式（権限再適用ブロック）についての記録である。現在の手順には含まれない。】

- **権限の再適用は、全ての生成が終わった後にまとめて実行する**
- **`composer install`を伴わない`config:cache`単独の実行でも、権限の再適用は必要である。** 設定を1行変えるだけの作業でも省略できない。実測の詳細は38節を参照
- **`find ... -exec chmod g+s`を入れているのは、`chmod -R u=rwX,g=rX,o=`がsetgidを落とす可能性があるため。** 落ちるかどうかは実装依存で未検証だが、明示的に付け直せばどちらでも同じ結果になる。setgidが落ちると、次に`view:cache`を実行したとき`storage/framework/views/`のファイルがグループ`<USER>`で作られ、www-dataから読めなくなる
- **完了確認は`php artisan about --only=cache`。** `Config` / `Routes` / `Views`が`CACHED`であること（`Events`は`NOT CACHED`でよい）

【7-4e】`npm ci` / `npm run build` は 7-4e で CI へ移した。サーバーの `bin/deploy.sh` はビルドをせず、CI が作った成果物を受け取るだけになった。詳細はこの節の「ビルドを CI へ移した」。

【以下は 7-4b より前の方式（権限再適用ブロック）についての記録である。現在の手順には含まれない。】

この権限再適用ブロックは2026-08-23に実機で実行し、以下を確認済み。

- `storage`系が`drwxrws---`
- `bootstrap/cache`が`drwxr-s---`、配下のファイルは`-rw-r-----` / `-rwxr-x---`
- `.env`が`-rw-r-----` `<USER>`:www-data
- 全ページと問い合わせフォームが正常に動作し、新規エラーなし

**【後日の訂正（7-5b）】上の確認のうち、問い合わせフォームが正常に動作したという部分は、成立していなかった。**

実測（2026-09-23）：本番の`laravel.log`に残っている問い合わせフォームの記録は4件で、**4件すべてがスパム判定で送信されずに終わっていた。そのうち2件は2026-08-23、すなわち上の確認を行った当日のものである。** 送信元のIPアドレスとブラウザはいずれも同一で、作業者自身の送信である。

**当時の確認は、画面に成功メッセージが出たことを、フォームが正常に動作した証拠として使っていた。** スパム判定は送信せずに成功を返す設計であるため、**画面の表示からは区別できない。** 当時は`MAIL_MAILER=log`であり、届かないのが当然の状態だったため、届かないことからも気づけなかった。**そして判定で止まった場合、問い合わせの内容はログにも残らない。**

**動作確認が教えてくれるのは、今の組み合わせで動くかだけである。画面に成功メッセージが出たことは、送信が行われた証拠にはならない。** この一件は、その実例が2ヶ月にわたって記録に残っていたものである。

**原因は未確定である。推測：判定が値の有無ではなくキーの有無を見ているため、空の隠しフィールドが常に判定に掛かっている。** 4件中4件という結果とは整合するが、**実装を読んで確認していない。7-5cで扱う。**

**【後日の解消（7-5c-1）】** 実測（2026-09-26）：原因を特定して修正し、デプロイしたうえで、**本番のフォームから送信してメールが届くことを確認した。** 同時に、本文にURLを3つ入れて送ると利用者にエラーが表示され、メールが送られないことも確認した。

**原因は、判定が「入力が空のときは空文字列で届く」ことを前提にしていたのに対し、Laravelのグローバルミドルウェアが空文字列を`null`に変換していたことである。** 判定の式は単体では正しく、ミドルウェアも既定の動作であり、**どちらも単体では誤っていなかった。誤っていたのは、入力の形についての前提である。**

**当時の確認の形も記録する。** 入力は2通り（囮のフィールドを埋める／埋めない）用意していた。**しかし結果を「エラーが出ていないこと」で読んだ。エラーの有無は2通りのどちらでも同じであり、2通りを区別できない場所だった。** 区別できる情報は同じログの中にあった——スパム判定の記録が2件書かれていた。

**対照実験を組んでも、結果を読む場所が両者を区別しないなら、実験は何も教えない。**

### CI ワークフローの整理（7-4g）

**action の版を v7 に上げた**

`ci.yml` と `deploy.yml` の `actions/checkout` と `actions/setup-node` を `@v5` から `@v7` へ上げた。`v5` が非推奨だったからではない。非推奨化の対象は Node.js 20 ランタイムであり、`v5` は既に Node 24 に更新済みで対象外だった。上げた理由は、このリポジトリの使い方に影響する変更が見当たらず、据え置く理由もないため。上げて壊れれば CI が赤くなる（静かに壊れない）。`actions/upload-artifact` と `actions/download-artifact` は、調査の時点で既に最新版だった。

**shellcheck を CI に足した**

`ci.yml` に、`ubuntu-latest` ランナーへ最初から入っている shellcheck を使うステップを足した。インストールのステップは無い。閾値は `--severity=warning` にしている（理由は下記）。`bin/*.sh` に `shellcheck disable` の抑制注釈は無い。理由は普通の日本語コメントとして残している。

- `bin/deploy.sh` の `cleanup()`：直接は呼ばれず `trap cleanup EXIT` 経由で呼ばれる、という趣旨のコメントがある（SC2329 が指摘する内容についての誤検出の記録）
- `bin/deploy.sh` と `bin/rollback.sh` の `ls -1d`：世代名は `date` が作る数字とハイフンのみで、SC2012 が警戒する空白・改行を含む名前にはならない、という趣旨のコメントがある。形式はこの節の「スクリプトの設計判断」に定めている

**開発機で走らせる shellcheck と、CI（`ubuntu-latest`）内蔵の shellcheck は、版が違いうる。** 実測（2026-09-15）：開発機（Docker、`koalaman/shellcheck:stable`）は 0.11.0、CI のランナーが内蔵する版は `actions/runner-images` の公開資料上 0.9.0-1（CI が実際に使った版そのものをログから読んだわけではない）。

この違いが実際に問題を起こした。版が違うと、同じ問題に対して異なる検査 ID・異なる行が報告されることがある。実測（2026-09-15）：開発機の 0.11.0 は `cleanup()` の関数定義行に SC2329（「この関数は呼ばれていない」）を報告したが、CI 側は SC2329 を持たず、代わりに `cleanup()` 内の `rm -rf "$incoming"` の行に SC2317（「到達不能に見えるコマンド」）を報告した。**SC2329 の抑制注釈は SC2317 を抑えない。** SC2317 用の注釈を足す案は、以後も両方の ID を追いかけ続けることになるため採らなかった。

（当初「新しい版で SC2317 が分割され、関数には SC2329 が割り当てられた」という理解で書いていたが、これは確認していない推測だった。shellcheck の CHANGELOG を確認したところ、SC2329 は v0.11.0（2025-08-03）で新設された別の検査であり、SC2317 は同じ v0.11.0 で「入れ子のコマンドに対して過剰に報告しないよう調整された」——CHANGELOG 原文は "SC2317 about unreachable commands is now less spammy for nested ones"——という、分割ではなく別々の変更だった。出典：[shellcheck CHANGELOG.md](https://github.com/koalaman/shellcheck/blob/master/CHANGELOG.md)。）

**したがって、開発機で0件になっても CI で0件になるとは限らない。** info レベルの検査は、版によって出たり出なかったりする。ゲートの基準が版で揺れるなら、ゲートとして成立していない。7-4c の「ゲートの基準は届く先で決まる」に照らすと、error / warning が届く先は「デプロイが壊れる」、info が届く先は「読みやすさ」「将来の耐性」である。実際に出た3件（SC2329・SC2012 × 2）は、いずれもこのリポジトリには当たらないものだった。**したがって閾値を `warning` にし、info は見ない。**

info を見ないことの代償は、将来の info が検出されなくなることである。実際に出た3件がいずれも当たらなかったという経験にもとづく判断であり、当たる info が出ないことを保証するものではない。

**ランナーイメージの更新で shellcheck の版が変わりうる、という性質もそれ自体は正しい。** ただし今回起きたのはそれとは別の原因（開発機と CI が最初から異なる版を使っていたこと）である。両方とも「版によって info の内容が揺れる」という同じ結論を支える、別々の事実として残す。

**shellcheck が捕まえるのは構文で、論理の誤りは捕まえない。** 7-4e で見つかった欠陥（古い世代の掃除の失敗を終了コードへ畳んでいた）は、構文としては正しく、shellcheck では検出されない。

**再利用可能ワークフローを採らなかった**

`ci.yml` と `deploy.yml` の `build` の二重管理は、7-4g で `node-version` の重複だけを消した（21節）。二重管理そのものは残っている。

根本解決の案（再利用可能ワークフロー）は採らなかった。呼び出し側のジョブは自分の `steps:` を持てないため、`ci.yml` を1ジョブから2ジョブへ組み替え、成果物を artifact で受け渡す構造に変える必要がある。`ci.yml` にもサードパーティの action が入り、実行時間も増える。二重管理が実害を出した回数は、7-4e で作ってから0回である。

【注記（2026-10-24）】「0回」は、2026-09-15 の時点の記載である

再検討すべき条件：

| 条件 |
| --- |
| `ci.yml` と `deploy.yml` のビルド手順が実際に食い違ったとき |
| ビルドのステップが増えて、手で揃える負担が実感できるようになったとき |
| `ci.yml` の構造を触る別の理由ができたとき（そのついでに行う） |

【追記（2026-11-09）】**action の指し方と `ubuntu-latest` は、今のままにする**（7-10d。人の判断）。

- **action は、今の版のタグ（`@v7` など）で指したままにする。** GitHub は、コミットのハッシュで指すことを推奨し、タグは作り手を信頼するときだけとする（出典：https://docs.github.com/en/actions/reference/security/secure-use 。2026-11-09 に確かめた）。それでもタグのままにする理由は次のとおり
  - 秘密の値（secrets）を使う `deploy.yml` の action は、GitHub 自身が作るもの（`actions/…`）だけである。ほかの作り手の action（`shivammathur/setup-php`）は、秘密の値を使わない `ci.yml` にだけある（2026-11-09 に両方のファイルを読んで確かめた）。付け替えられたときの被害の範囲が小さい
  - ハッシュにすると、脆弱な action の Dependabot の通知が作られなくなり（同じ出典）、同じ大きな版の中の新しい版も、手で付け替えるまで使われない
  - 再検討の条件：秘密の値を使うワークフローに、ほかの作り手の action を足すとき／使っている action が付け替えられた事件の告知を見たとき
- **`ubuntu-latest` は今のままにする。** `ubuntu-latest` は、2026-10-19 から数週間かけて Ubuntu 24.04 から 26.04 へ移り、2026-11-19 までに移り終える予定である（出典：https://github.com/actions/runner-images/issues/14748 。2026-11-09 に確かめた）。本番（26.04）と揃う向きの変化である。次に移るときの告知は、`actions/runner-images` の Announcement の issue に出る（出典：https://github.com/actions/runner-images 。同日）。このリポジトリの CI が今どちらの版で動いているかは、確かめていない
  - 再検討の条件：CI と本番の OS の版が食い違ったことで、CI の結果が本番と変わったとき

### CSS の未定義の変数の検査（7-8b-5）

`ci.yml` のビルドのステップの直後と、pre-commit（lint-staged）に、`npm run check:css-vars`（`scripts/check-css-vars.ts`）を足した。`var(--名前)` の名前を間違えても、ビルド・lint・型の検査・テストのどれも止めず、ブラウザでは指定が無視されて画面が黙って崩れるためである。7-6b で、`app.css` の値が定義の無い名前に書き換えられ、区切り線が表示されない状態が一度あった。気づいたのは、画面ではなくファイルを読んだときだった。

- **定義があるかは、ビルドの成果物（`public/build/assets/*.css`）で判定する。** Tailwind はクラスで使われている変数だけを成果物に出す。`@theme` に定義があっても、TSX の中で直接 `var()` で参照すると、ブラウザに届かないことがある
  - 【訂正（2026-10-24）】上の「TSX の中で直接 `var()` で参照すると、ブラウザに届かないことがある」は、確かめていない推測で、外れていた。開発環境で確かめたところ（2026-10-24）、どのクラスでも使われていない `@theme` の変数を、TSX の `style` で `var()` として参照すると、Tailwind はその変数の定義を成果物に出した。Tailwind は、クラスに加えて、ソースの中の `var(--名前)` も見て `@theme` の変数を出すと読める（推測。Tailwind の文書では確かめていない）。成果物で判定するこの検査が見つけるのは、名前の打ち間違いなど、`@theme` にも成果物にも定義の無い名前である
- 使用として集めるのは、成果物の CSS と `resources/js/` の TS・TSX の中の、代わりの値の無い `var(--名前)` である。代わりの値を書いた `var(--名前, …)` は、定義が無くても代わりの値が使われるため対象にしない
- 成果物が無いとき（ビルドの前）は失敗にする。pre-commit では、CSS・TS・TSX が変わったときにビルドしてから検査する。ビルドは作業ツリーの内容で行い、`public/build` を作り直す。実測（2026-10-23、開発環境のコンテナ）：ビルドは約0.6秒、検査は約0.2秒
- 見つけないもの：Tailwind のクラス名の書き間違い。代償として、このスクリプトを1つ持ち続ける
- `deploy.yml` の `build` ジョブには足さない。検査は CI の役目であり、デプロイは CI の緑を確かめてから起動する（この節）

### デプロイの後の応答確認（7-9c）

【追記（2026-10-31）】7-9c で Basic 認証を撤去した（33節の【追記（2026-10-31）】）後に、`deploy.yml` に `verify` ジョブを足した（`4345fac`）。

- **中身**：`bin/check-site.sh` を、公開の URL（`https://new.ikshowcase.site`）を引数にして動かす。引くのは `/`・`/works`・`/about`・`/contact`・`/sitemap.xml`・`/robots.txt` の6つで、`ci.yml` の本番と同じ依存構成での表示確認と同じ。どれか1つでも `200` でなければ、そのパスと状態コードを出して終了コード1 にする（6つすべてを引いてから終わる。どのパスが壊れているかを一度に見るため）
- **引き直し**：接続できなかったとき（`000`）と `5xx` のときだけ、5秒あけて3回まで引く。**回数と間に実測の根拠は無い。** `bin/deploy.sh` は `public/build` の付け替えとキャッシュの作り直しを終えてから戻るので、デプロイが原因の揺れは見込んでいない。通信の一時的な失敗への備えだけである。`4xx`（`401`・`404` など）は待っても変わらないので、引き直さない。`curl` は接続5秒・全体15秒で打ち切る。リダイレクトは追わない（`3xx` も失敗にする）。ジョブの `timeout-minutes` は10分で、引き直しを使い切ったときの最長（6つ ×（15秒 × 3回 ＋ 5秒 × 2回）＝ 330秒）より長い
- **別のジョブにした理由**：`deploy` ジョブは鍵を `~/.ssh` に置き、`permissions: {}` で、リポジトリを取り出さない。そこでリポジトリのコード（`bin/check-site.sh`）を動かさないように、`verify` は `needs: deploy`・`permissions: contents: read`・secrets なしの別のジョブにした（`build` ジョブと `deploy` ジョブを分けたのと同じ考え方。この節の「ビルドを CI へ移した（7-4e）」）。`deploy` が失敗すれば `verify` は動かない。どれかのジョブが失敗すれば、run は失敗と表示される
- `bin/check-site.sh` は `ci.yml` の shellcheck（`bin/*.sh`）の対象に入る。手元からも動かせる
- **わざと止めた**（2026-10-31 08:26 UTC、Basic 認証を外す前）：手元から、認証の情報を渡さずに今の本番へ向けて動かし、6つとも `401`、終了コード1 になった
- **初回**：Deploy #26（`4345fac`、2026-10-31 08:41:36〜08:43:10 UTC）で、`build`・`deploy`・`verify` の3つとも成功した（GitHub の公開 API で見たジョブの結果。`verify` のログの中身は、この記録を書いた Claude Code は見ていない）。認証を撤去した後の最初のデプロイで、公開中のデプロイとしても最初だった（台帳 41-5 の、公開後のデプロイの行の注記）

**判断：デプロイの後に人がブラウザでトップを開く確かめ（「デプロイの前後に人が行うこと」の手順3）は残す。`verify` はそれに足す仕組みとする**（人の承認、2026-10-31）

- 人の理由：「デプロイ後は、どのみち人が確認した方が確実な上、そこまでの手間ではない」。「`verify` が緑であることを見る」に置き換えると、盲点が増える
- `verify` が見るのは6つのパスの状態コードだけで、表示の中身や、作品・開発ログの詳細のページは見ていない（台帳 41-15）

【注記（2026-11-04）】7-9g で、引くパスの一覧を `bin/check-site.sh` の1か所にまとめ、`ci.yml` の本番と同じ依存構成での表示の確認からも、このスクリプトを呼ぶ形にした（`36b3af0`）。2か所に同じ一覧があると、片方にだけページを足したとき、もう片方が黙って見なくなるため。作品の詳細（`/works/portfolio-engineer`）と開発ログの詳細（`/logs/portfolio-engineer`）を1件ずつ足し、8つにした。上の「6つ」は、書いた時点の数である。`timeout-minutes` は10分のままで、引き直しを使い切ったときの最長は8つで440秒になる（`deploy.yml` のコメントを直した）。詳細のページは1件ずつ見るようになったが、表示の中身は今も見ない。手元から本番に向けて動かし、8つとも `200` だった（2026-11-04 07:04 UTC）。`verify` が新しい一覧で動くのは、次の Deploy から

---

## 31. トラブルシューティング：--no-dev で欠ける暗黙依存

初回公開時に500エラーが発生した。原因は`symfony/yaml`が本番の`vendor/`に無かったこと。

- league/commonmarkのFrontMatter拡張は`symfony/yaml`を**suggest（推奨）**として宣言しており、必須依存ではない
- 開発環境では`laravel/sail`（`require-dev`）が間接的に引き込んでいた
- `composer install --no-dev`でその引き込みが消え、Markdownのfront matter解析が失敗した

対処：`composer require symfony/yaml`で`require`に明示追加した。

- **ホストのMacはPHP 8.4であり、composer.jsonの`php ^8.5`を満たさないため、composerをホストで実行できない。** Sailコンテナ内（PHP 8.5）で実行した。このリポジトリのcomposer操作は今後コンテナ内で行う
  - 【注記（2026-10-24）】作業端末の PHP の版は、2026-08-23 の時点の記載である。今は、開発環境のコマンドをすべてコンテナの中で行う（`docs/environment.md`）
- `--ignore-platform-req=php`で押し通す方法は採らない。「本番と同じPHPで依存解決する」前提が壊れるため

### 同じ事故をCIで先に踏む（7-4c）

この事故の型は、「`require`と`require-dev`の振り分けの誤りが、開発環境では`require-dev`が入っているために見えず、本番の`--no-dev`でだけ現れる」というものである。今回は`symfony/yaml`の欠落だったが、同じ型の誤りは今後も起こりうる。開発環境で`php artisan test`が緑でも、本番でだけ500になる。

7-4cで、CIのジョブの最後に本番と同じ構成へ入れ替える手順を加えた。`composer install --no-dev --optimize-autoloader`のあと`php artisan serve`を立て、固定した6パス（`/`、`/works`、`/about`、`/contact`、`/sitemap.xml`、`/robots.txt`）を実際に引いて、すべて200であることを確認する。

パスを固定したのは、個別の作品スラッグを列挙するとページが増えるたびにCIの修正が要るためである。`/sitemap.xml`はworksとlogsを全件走査するのでコンテンツの増加に自動で追随し、`/about`はMarkdownのレンダリング経路を、`/contact`はfront matterを通らない暗号化の経路を通す。

【注記（2026-11-04）】7-9g で、引くパスの一覧を `bin/check-site.sh` の1か所に移し、このステップはそのスクリプトを手元のサーバーに向けて呼ぶ形にした（`36b3af0`）。作品と開発ログの詳細を1件ずつ足し、8つにした。個別の slug を全件は並べない、という上の理由は変えず、代表の1件にした。slug を変えて直さなければ、404 で CI が赤になる（30節の「デプロイの後の応答確認（7-9c）」の【注記（2026-11-04）】）

このステップはジョブの末尾にある。`composer install --no-dev`が`phpunit`を消すため`php artisan test`より後に、`npm run build`の成果物（`manifest.json`）が要るためビルドより後に置く必要があり、この2条件を満たす位置がジョブの末尾になる。

---

## 32. ESM（Ubuntu Pro）を有効化しない判断

### 当初の判断（7-3c-3）

`pro security-status`で保留中の3件は`node-lodash` / `node-lodash-packages` / `node-shell-quote`であり、いずれも`apt install npm`が引き込んだuniverseのパッケージである。本番のWebリクエスト処理には無関係。

- **Node.js をサーバーから削除した。** 7-4e でビルドを CI へ移し、サーバーで Node を使う理由が無くなったため（21節・30節）、新方式が本番で成功したことを確認したうえで apt パッケージ（`nodejs` / `npm`）を除去した（合計460個。詳細は21節）。**ここに挙げた3件（`node-lodash` / `node-lodash-packages` / `node-shell-quote`）が実際に消えたことを確認した。** 実測（2026-09-11）：本番サーバーで `dpkg -l node-lodash node-lodash-packages node-shell-quote` を実行し、3件とも `dpkg-query: no packages found matching ...` の応答だった。もう一つの確認手段である `pro security-status` の再実行は行っていない（未実行）
- ESMは外部サービスへの依存を増やすため、それに見合う対象が存在しない現状では有効化しない

### 前提の確かめ直し（2026-10-21）

当初の判断の前提だった3件は、7-4e で Node.js をサーバーから外したときに消えた（上の箇条）。前提が消えたため、本番の universe のパッケージを確かめ直した。

**実測（2026-10-21）**

- `php8.5-fpm`（universe）と `php8.5-cli`（main）は、`apt-cache show` の `Source:` がどちらも `php8.5` だった。どちらも `8.5.4-0ubuntu1.4` が `resolute-security` から入っていた
- 本番に入っている universe のパッケージを `dpkg-query` と `apt-cache show` で一覧にすると32行だった。`pro security-status` は universe/multiverse を30と数えた。差の2件の理由は分かっていない
- Ubuntu Pro には接続していない。`pro security-status` は、個人の無料の契約は5台までと案内している

universe のパッケージを、ソースパッケージで分けると次の3つになる（2026-10-21）。

| まとまり | パッケージ |
| --- | --- |
| main と同じソース | `php8.5-fpm`・`php8.5-intl`・`php8.5-zip`（ソースは `php8.5`）。同じだと推測しているもの（確かめていない）：`php-intl`（ソースは `php-defaults`）、`qemu-guest-agent`（ソースは `qemu`） |
| ソースも universe（Composer の一式） | `composer`、`php-composer-*` の7つ、`php-symfony-*` の7つ、`php-psr-*` の2つ、`jsonlint`、`php-enum`、`php-json-schema`、`php-react-promise`、`php-seld-signal-handler`、`libzip5` |
| ソースも universe（それ以外） | `fail2ban`（`active`・`enabled`）、`ifupdown`・`ifenslave`・`vlan` |

**推測（Ubuntu の公式の文書では確かめていない）**：Canonical は main のパッケージを含むソースを、ソースごと保守する。そのため、同じソースから作られる universe のパッケージ（`php8.5-fpm` など）も、main と同時に修正を受ける。保守の範囲は、パッケージの区分（main・universe）ではなく、ソースで決まる。また、自動更新（9節）は区分ではなく置き場所（`-security`）で選ぶため、universe のパッケージでも、修正版が置かれれば自動で入る。上の実測（同じ版・同じ置き場所・同じソース）は、この推測と合っている。

ソースも universe のパッケージは、修正版が配られる保証が無い。ESM（Ubuntu Pro）は、その保証を足す仕組みである（推測。これも公式の文書では確かめていない）。**ESM がどのパッケージを、どの重大度まで対象にするかは確かめていない。**

### 判断（2026-10-21）：有効にしない

当初の判断を維持する。理由：有効にして得られるものが、このプロジェクトの運用に必要だと感じない（本人の判断、2026-10-21）。次の3つを踏まえた。

- **実質のリスク**：訪問者の要求の経路は、main と同じソースで保守されている（上の推測による）。ソースも universe のものは、外からの入力を受けないか、受けても段階的な防御が重なる
- **全体の防御**：このサーバーの防御は、パッケージの更新だけに頼っていない
- **運用の方針**：このサイトはポートフォリオであり、常時誰かに見られることはほぼない

### 脆弱性が見つかったときの代わりの手段

修正版が配られる保証が無いことは、対応の手段が無いことではない。

- `fail2ban`：止める、または消す。鍵だけの認証と `AllowUsers`（7節）で、侵入の守りは変わらない
- Composer の一式と `libzip5`：公式の配布物の Composer に切り替える（18節）
- `ifupdown`・`ifenslave`・`vlan`：代わりの手段は決めていない

### 再検討の条件

| 判断を支えるもの | 崩れる条件 | 気づく経路 |
| --- | --- | --- |
| 実質のリスク（訪問者の要求の経路が、main と同じソースで保守されている） | 訪問者の要求の経路が、ソースも universe だけのパッケージに依存するようになったとき | そのパッケージを入れる作業の中で、人が気づく |
| 有効にして得られるもの（ESM で入る修正）が、運用に必要ない | ESM で入る修正が出たとき。件数だけでなく、対象のパッケージと脆弱性の中身を確かめ、上の実質のリスクに照らして判断する | 月次の点検（40節）で `pro security-status --esm-apps` を動かし、対象のパッケージと修正の有無・中身を確かめる。ログイン時の表示には、ESM で入る修正の件数の行が出ていなかった（2026-10-21） |
| 運用の方針（ポートフォリオで、常時誰かに見られることはほぼない） | このサーバーで他のプロジェクトを動かすなど、使い方が変わったとき | 人が気づく |

---

## 33. 公開範囲の制限（Basic認証）

**目的**：名前を配る前に、到達できる相手を自分だけに絞る。

### なぜ証明書取得より前に行うか

公的に信頼される証明書は、Certificate Transparencyという公開の追記専用ログに必ず記録される。ログは誰でも監視でき、新しいホスト名を拾って走査するボットが実在する。証明書を取得した時点で、`new.ikshowcase.site`の存在が公表される。DNSを引いただけの段階とは前提が変わるため、閉じるのが先になる。

### 手順

```bash
openssl passwd -6
```

プロンプトに応答してパスワードを入力し、`$6$`で始まるハッシュを得る。パスワードをコマンドラインに書かないのは、シェルの履歴に平文で残るため。

```bash
sudo tee /etc/nginx/.htpasswd > /dev/null <<'EOF'
<USER>:<PASSWORD_HASH>
EOF

sudo chown root:www-data /etc/nginx/.htpasswd
sudo chmod 640 /etc/nginx/.htpasswd
```

【写し（2026-10-24 に注記）】`.htpasswd` は中身が秘密なので、この文書には値を書いていない。突き合わせるときも中身は比べず、下の検証の `ls -l` と `sudo -u www-data test -r` で権限だけを見る

### 検証

```bash
ls -l /etc/nginx/.htpasswd
sudo -u www-data test -r /etc/nginx/.htpasswd && echo "readable" || echo "NOT readable"
```

期待する出力：`-rw-r----- 1 root www-data`、および`readable`

```bash
curl -s -o /dev/null -w '%{http_code}\n' \
     -H 'Host: new.ikshowcase.site' http://<SERVER_IP>/
curl -s -o /dev/null -w '%{http_code}\n' \
     -H 'Host: new.ikshowcase.site' http://<SERVER_IP>/.well-known/acme-challenge/test
curl -s -o /dev/null -w '%{http_code}\n' \
     -u '<USER>' -H 'Host: new.ikshowcase.site' http://<SERVER_IP>/
```

期待する出力：`401`、`404`、`200`

`Host`ヘッダを明示すれば、DNSの設定状況に関わらず、サーバー側の設定だけを検証できる。25節で`default_server`を444に振り分けた後はIP直打ちでは到達できず、DNS設定前は名前でも到達できないため、この書き方が唯一DNSに依存しない確認手段になる。

### 判断と注意

- **apache2-utils（htpasswdコマンド）は導入しない。** 既に入っているopensslで生成したSHA-512 crypt形式をNginxが検証できることを実測で確認した。導入するパッケージを増やさない方針（13節：Apache関連を避けた判断、およびインストールするソフトウェアが減れば攻撃面と更新対象が減るという理由）と整合する
- **所有権の設計は22節と同じ。** 所有者は変更する人（root）、グループは読む人（www-data）、その他はアクセス不可。権限の表示を読むのではなく、`sudo -u www-data`で実際に読めるかを試す
- **`/.well-known/acme-challenge/`の確認は404であること。** 401なら認証がかかったまま、404なら認証を抜けてファイルを探しに行った証拠。「設定に書いた」ではなく「実際に外れている」ことの確認であり、16節の`function_exists()`による確認と同じ考え方
- **HTTPS化前は、資格情報が経路上を平文で流れる。** したがって他で使用しているパスワードを流用してはならない。7-3d-2のHTTPS化で解消する
  - この問題は36節で解消される。認証を443番へ移し、80番を転送専用にしたため、資格情報が暗号化されていない経路を流れる経路が消えた
- この設定は暫定であり、7-9で撤去する

【追記（2026-10-31）】**7-9c で Basic 認証を撤去した**（人がサーバーで行った）。上の手順と検証は、設定した当時のものとして残す。

- 撤去の前に、`sites-enabled/` が `default-deny` と `portfolio` へのリンクだけであることと、`portfolio` の80〜82行が認証の3行（コメント・`auth_basic`・`auth_basic_user_file`）であることを見て、`portfolio` の控え（`portfolio.bak`）を取った
- 3行を、1行ずつ文字列を指定した `sed` で消した（範囲の指定は使わない）。控えとの `diff` は `80,82d79` で、その3行だけだった。`nginx -t` が通ってから `systemctl reload nginx` を行った
- 外からの確かめ：`https://new.ikshowcase.site/` は `HTTP/2 200` で `www-authenticate` の行が無く、`http://` は `301` だった。時刻は記録していない（応答確認のコミットを push した 08:39 UTC より前）
- 公開の後の確かめ（30節・38節）が済んだ後に、`grep -rn htpasswd /etc/nginx/` で参照が控え（`portfolio.bak`）の82行だけであることを見て、`.htpasswd` と控えを `rm` で消した。その後の `grep` は出力なし、`nginx -t` は成功した
- 作り直すときは、この節の手順（`openssl passwd -6` と `tee`）で `.htpasswd` を作り、36節の【注記（2026-10-31）】にある3行を `portfolio` に戻す
- 台帳 41-5 にあった「Basic 認証のユーザー名が OS のユーザー名と同一」は、撤去で解消した（41-9）

---

## 34. DNS の設定（ムームーDNS）

**目的**：`new.ikshowcase.site`が新サーバーを指すようにする。

### ムームーDNSの構造

ムームーDNSには2つの層があり、両方が同時に有効である。

| 区分 | 内容 |
|---|---|
| 設定1 | 「この名前を自社のどのサービスに割り当てるか」を選ぶ。IPアドレスは指定できない |
| 設定2（カスタム設定） | レコードを1本ずつ記述する。外部サービスを使う場合はこちら |

共存することは実測で確認した。apexとwwwのAレコードは設定2に存在し、apexのMXとSPFのTXT、および`_dmarc`のTXTは設定2に存在しないが、いずれも実際に引ける。後者3本は設定1から生成されている。

実測（2026-09-21）：設定2の画面に並ぶ行は6本（apexのA、wwwのA、newのA、`resend._domainkey`のTXT、`send`のMX、`send`のTXT）。一方、権威サーバーに引けるレコードは、この6本に加えてapexのMX、apexのTXT（SPF）、`_dmarc`のTXTがある。差の3本はいずれもロリポップのメールサービスに関わるレコードであり、設定1が1つの束として生成していると考えられる（推測。確認していない）。

**管理画面と権威サーバーは、別の問いに答える。** 設定2の画面が見せるのは「手で書いたレコード」であり、設定1が生成したレコードは現れない。したがって、レコードが存在するかどうかの判定には、常に権威サーバーへの問い合わせを使う。管理画面は「何を書いたか」を、権威サーバーは「何が効いているか」を答える。

設定2に既存の3本（Resend用。今回は触っていない）：

| サブドメイン | 種別 | 役割 |
|---|---|---|
| resend._domainkey | TXT | DKIMの公開鍵 |
| send | MX | 配信不能通知の受け取り先 |
| send | TXT | sendサブドメインのSPF |

### Resendのレコードがapexと`send.`に分かれている理由（7-5a）

設定2の3本は、apexと`send.`サブドメインの2箇所に分かれている。役割が違うためである。

| レコード | 置き場所 | 担っているもの |
|---|---|---|
| `resend._domainkey` TXT | apex | DKIMの公開鍵。署名するドメインがapexになるため、Fromヘッダをapexにしてもアラインメントが取れる |
| `send` TXT（SPF） | `send.`サブドメイン | 封筒の差出人（envelope sender / Return-Path）のドメインに対するSPF |
| `send` MX | `send.`サブドメイン | 配信不能通知（バウンス）の受け取り |

出典：Resendは既定でドメインの`send`サブドメインをReturn-Pathに使う。"By default, Resend uses the `send` subdomain for the Return-Path address."（Resend公式ドキュメント Configure a custom Return Path。2026-09-21取得）

**この分離により、apexのTXT（SPF）に手を入れずに済む。** SPFの照合対象は封筒の差出人のドメインであり、封筒の差出人が`send.ikshowcase.site`である限り、apexのTXTは引かれない。apexのTXTはロリポップ向けのSPFを宣言しているため、書き換えるとロリポップ側から送られたメールの扱いが変わる。

**Fromヘッダのドメインはapexにする。** DKIMの公開鍵がapex直下にあり、署名ドメインがapexであれば、DMARCのアラインメントがDKIM側で成立する。**ただし署名ドメイン（`d=`の値）は、確認した公式文書の範囲では明示的な記載が見つからなかった。DNSの鍵の置き場所からの推測である。届いたメールのヘッダで実測すること**（7-5bで行う）。

【注記（2026-10-24）】この実測は済んだ。2026-09-23 に届いたメールのヘッダで、署名の1つの `d=` が `ikshowcase.site` だった（この節の下の【追記（7-5b）】）

実測（2026-09-21）：`_dmarc`のTXTは`v=DMARC1; p=none;`である。`p=none`は、認証に失敗しても特別な扱いを求めないという指定である。**`rua=`（レポートの送り先）が含まれていないため、DMARCの判定結果はどこにも報告されない。設定は存在するが、観測には使えない。**

**レポートの宛先（`rua=`）を設定しない判断（7-5e）**

**`rua=`を設定しない。** 現在の`_dmarc`の値は`v=DMARC1; p=none;`のままとする。

【注記（2026-10-24）】この値は、2026-09-29 の時点の記載である。今の値は `dig +noall +answer @dns01.muumuu-domain.com _dmarc.ikshowcase.site TXT` で見る

**理由1**：**送信の経路はResendの1本だけであり、DKIMもSPFも揃っていることを実測で確認している。** レポートで洗い出す対象がほとんど無い。

**理由2**：**別のドメインのアドレスをレポートの宛先にするには、送り先のドメイン側に許可のレコードが必要である。**

```
<レポートを出す側のドメイン>._report._dmarc.<受け取る側のホスト>   TXT   "v=DMARC1;"
```

出典：RFC 7489 の§7.1（https://datatracker.ietf.org/doc/html/rfc7489 ）。

**したがって、無料のメールサービスのアドレスを宛先にすることはできない。** そのドメインにレコードを置けないためである。

**理由3**：**許可のレコードが無い場合、規格に従う生成側はレポートを送らず、従わない生成側は送ってくる。** つまり**一部だけが届き、届いているように見える状態になる。** これは「レポートが来ているから監視できている」という誤った読み方を招く。

**理由4**：**レポートは圧縮されたXMLであり、読むには手間がかかる。** 受け取るようにしても読まない形になりやすい。

**再検討の条件**

- **送信の経路を増やしたとき**（別の送信サービスを足す、自分のドメインの名義で別の経路から送る、など）
- **`p`を`quarantine`または`reject`へ上げる判断をするとき**

**どちらの場合も、認証が揃っていない経路が生じうるため、観測する手段が必要になる。**

実測（2026-09-21）：`send`のMXは`10 feedback-smtp.ap-northeast-1.amazonses.com.`、`send`のTXTは`v=spf1 include:amazonses.com ~all`である。バウンスの受け取りとSPFの許可が、Resendのドメインではなく`amazonses.com`を指している。**推測：ResendはAmazon SESを送信の基盤として使っていると考えられる。Resendの公式文書では確認できていない。** この推測が正しい場合、依存の連鎖は「アプリ → Resend → Amazon SES → 受信側」となり、Resend自身の障害だけでなくAmazon SES側の障害も経路に入る。

**【追記（7-5b）】上の推測に、実測の裏づけが3件加わった。** 実測（2026-09-23）：本番から1通送信し、届いたメールのヘッダを読んだところ、(1)`X-SES-Outgoing`のヘッダが存在した、(2)`Received:`の経路に`smtp-out.ap-northeast-1.amazonses.com`が現れた、(3)**DKIM署名が2つ付いており、片方の`d=`が`ikshowcase.site`、もう片方が`amazonses.com`だった。両方ともpassしている。** **ただし、Resendの公式文書で確認できていないことは変わらない。** 実測が示しているのは、この1通がAmazon SESの設備を通ったことであり、Resendの構成そのものではない。

### 制約

- TTLは3600秒で固定であり、変更できない
- 反映には最大1時間かかる（公式の記載）
- 優先度欄はMXとSRVのみが対象。空欄の場合は自動的に50が入る
- サブドメイン欄が空欄の場合、apex（ikshowcase.site）のレコードになる
- 【注記（2026-10-24）】上の制約は、2026-08-25 の時点のムームーDNS の仕様の記載である

### 追加した行

| サブドメイン | 種別 | 内容 | 優先度 |
|---|---|---|---|
| new | A | `<SERVER_IP>` | 空欄 |

### 検証

変更前と変更後で同じコマンドを実行し、照合する。

```bash
dig +noall +answer @dns01.muumuu-domain.com ikshowcase.site SOA
dig +noall +answer @dns01.muumuu-domain.com new.ikshowcase.site A
dig +noall +answer @dns01.muumuu-domain.com ikshowcase.site A
dig +noall +answer @dns01.muumuu-domain.com ikshowcase.site MX
dig +noall +answer @dns01.muumuu-domain.com ikshowcase.site TXT
dig +noall +answer @dns01.muumuu-domain.com www.ikshowcase.site A
```

変更前の状態（`<LOLIPOP_IP>`はロリポップのIP）：

| 対象 | 値 |
|---|---|
| NS | dns01.muumuu-domain.com / dns02.muumuu-domain.com |
| apex A | `<LOLIPOP_IP>` |
| apex MX | 50 mx01.lolipop.jp. |
| apex TXT | v=spf1 include:_spf.lolipop.jp ~all |
| www A | `<LOLIPOP_IP>` |
| new A | 存在しない |

変更後：newのAが`<SERVER_IP>`になり、他の4本は一切変化していない。

### 通常の経路での確認（権威サーバーでの確認が済んだ後）

```bash
dig +noall +answer new.ikshowcase.site A
curl -s -o /dev/null -w '%{http_code}\n' http://new.ikshowcase.site/
curl -s -o /dev/null -w '%{http_code}\n' -u '<USER>' http://new.ikshowcase.site/
```

期待する出力：`<SERVER_IP>`、`401`、`200`

レコードが引けることと、その名前でサーバーに到達できることは別である。権威サーバーへの直接問い合わせは反映の判定に使い、通常の経路でのdigとHTTPの応答で、名前→IP→Nginx→認証という経路全体が通っていることを確認する。反映には最大1時間かかるため、ここで引けない場合は時間をおいて再確認する。

### 判断の理由

- **権威サーバーに直接聞く（`@dns01.muumuu-domain.com`）。** 通常のdigは途中のキャッシュを経由した答えを返す。とくに**「存在しない」という答えもキャッシュされる**（キャッシュされる秒数はSOAレコードの最終フィールド。このzoneでは3600秒）。追加前に通常の経路で引いてしまうと、追加後もその時間だけ見えない可能性がある
- **反映の判定にはSOAのシリアルを使う。** 管理画面が「保存しました」と表示することと、権威サーバーの答えが変わることは別である。シリアルはUnix時刻であり、変更のたびに更新される
- **この検証の要点は、足した行が見えることではなく、足していない行が変わっていないことである。** 変更前の状態を先に記録し、後で照合する形にしたのは、apexのMXとTXT（SPF）で壊れたときの現れ方が違い、一方が静かに壊れるためである。
  - **MXが消えると、apex宛のメールの受け取り先が分からなくなり、受信が止まる。**
  - **SPFは消えても送信は止まらない。** 照合結果が`None`になるだけである（出典：RFC 7208 §2.6.1・§8.1。2026-09-21確認）。
  - **消えるよりも、誤った内容に書き換わる方が危険である。** 結果は`Fail`（§8.4）または`Softfail`（§8.5）になり、受信側は拒否も迷惑メール扱いもできる。
  - **いずれの場合も、送った側にエラーは返らない。** ロリポップのサーバーは送出に成功し、受信側で静かに扱いが変わる。**この静かさが、変更前の記録と照合を必要にしている。**

【訂正（7-5a）】当初この理由を「MXとSPFが消えるとメールが停止するため」と記載していたが、SPFについては誤りである。SPFは送る側の許可証ではなく、受け取る側への申告であり、消えても送信は止まらない。**判断（変更前の状態を記録して照合する）は維持する。訂正が必要なのは理由の範囲のみである。**
- **自社サービスへの割り当ては設定2で行わないことが推奨されている。** 現状はapexとwwwのAが設定2からロリポップを指しており、この推奨に反している。既存の状態であり今回は触らない
  - 【注記（2026-10-24）】この状態は、2026-08-25 の時点の記載である。apex への切り替え（7-9）で変わる（台帳 41-5）
    - 【注記（2026-10-30）】7-9 では apex を切り替えないと決めた（38節の【追記（2026-10-30）】）。apex と `www` の A は、ロリポップを指したまま変えない

---

## 35. 証明書の取得（Let's Encrypt / certbot）

**目的**：証明書を取得する。Nginxへの適用は行わない。

### 判断：取得と適用を分ける

実測：`sudo certbot plugins`の出力に`nginx`が含まれることを確認した。certbotはNginxの設定を自動で書き換える機能を持つが、使わない。

使うと「証明書を取る」と「HTTPSを有効にする」が1つの操作に融合し、何が起きたかが見えなくなる。1節でスタートアップスクリプトを使わなかった判断、13節でphpメタパッケージを避けた判断と同じ形である。

分けることで安全にもなる。取得に失敗しても、動いているサイトは何も変わらない。

### 判断：certbotはsnapで導入する（aptを使わない）

- 実測：`apt-cache policy certbot` → resolute/universe、Candidateは`4.0.0-4`
- 実測：snapは導入済み。`systemctl is-active snapd.socket` → `active`、`snap list`が応答する

- 理由1：出典：Ubuntuの Stable Release Updates 方針では、リリース後の更新は限られた状況でのみ行われ、原則としてバグ修正とセキュリティ修正に限られる。ただし特定のパッケージ群には個別の例外規定が存在する（https://ubuntu.com/project/docs/SRU/stable-release-updates）。したがって「絶対に版が上がらない」のではなく、「原則として上がらず、上がる場合は個別の例外として定められている」が正確である。certbotにその例外が適用されているかは確認していない（推測：適用されていないと考えている）。aptで入れると、少なくとも原則の範囲では26.04のサポート期間中4.0.0のままになる
- 理由2：universeのため、セキュリティ更新も保証されない（32節で実測）
  - 【訂正（2026-10-24）】この「32節で実測」は誤りである。32節に、これを裏づける実測は無い（18節の 2026-10-21 の訂正と同じ）。32節は、ソースも universe のパッケージには修正版が配られる保証が無いと書くが、その根拠は Canonical の保守の範囲についての推測で、公式の文書では確かめていない
- 理由3：ACMEの仕様は変化し続けている。出典：証明書の有効期間は2027-02-10に64日、2028-02-16に45日へ短縮予定（https://letsencrypt.org/upcoming-features/）

代償：snapは自動更新されるため、予期しないタイミングで版が上がる。1節でスタートアップスクリプトを不使用としたのと同じ方針（入るものを自分で把握できる状態に保つ）と正面からぶつかる。それでもsnapを選んだのは、止まった瞬間にサイトが開けなくなる種類の道具では、「古いまま止まる」ほうが「勝手に新しくなる」より危険だと判断したため。

実測：導入結果はcertbot 5.7.0（aptの4.0.0に対して）

【注記（2026-10-24）】この版は、2026-08-26 の時点のものである。certbot は snap で自動更新される（37節）

```bash
sudo snap install core
sudo snap refresh core
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
certbot --version
```

- `--classic`：snapは通常、隔離された環境でソフトを動かす。certbotは`/etc/letsencrypt/`に鍵と証明書を書き、Webサーバーの公開ディレクトリにも触るため、隔離を外す指定が要る
- `ln -s`：snapのコマンドは`/snap/bin/`に置かれる。PATHに含まれない場面があるため、標準の場所から参照できるようにする

### 判断：チャレンジの置き場所はリポジトリの外に置く

出典：https://letsencrypt.org/docs/challenge-types/

HTTP-01チャレンジは、認証局が指定した文字列をWebサーバーに置かせ、外から取りに来る方式である。locationの`root`を差し替えれば、この経路だけ別の場所を見せられる。

- ACMEクライアントが`http://<ドメイン>/.well-known/acme-challenge/<トークン>`にファイルを置き、Let's Encryptのサーバーが複数の場所から複数回取りに来る
- 80番ポートでしか行えない。任意のポートは指定できない
- リダイレクトは10段まで追う。`http:`と`https:`のみ受け付ける。HTTPSへリダイレクトした場合、その先の証明書は検証されない
- ワイルドカード証明書の発行には使えない

3つ目（リダイレクトの追跡）は7-3d-2bに直接関わるため、必ず記載する。80番を443へ転送する設計にしても、この経路は成立する。

「消し忘れないようにする」ではなく「そもそもリポジトリに到達しない」構造にする。25節で`root`を`public/`に置いた判断と同じ形である。

```bash
sudo mkdir -p /var/www/certbot/.well-known/acme-challenge
sudo chown -R root:www-data /var/www/certbot
sudo chmod -R 755 /var/www/certbot
```

22節の`o=`（その他はアクセス不可）を適用しない。置かれるのは認証局に取りに来てもらう一時ファイルであり、公開されることが前提である。隠す対象がないところに規則を機械的に当てると、certbotがディレクトリを作る際に噛み合わない余地を増やすだけになる。

### 検証：認証局と同じ方法で経路を試す

```bash
echo ok | sudo tee /var/www/certbot/.well-known/acme-challenge/test > /dev/null
curl -s -H 'Host: new.ikshowcase.site' http://<SERVER_IP>/.well-known/acme-challenge/test
curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: new.ikshowcase.site' http://<SERVER_IP>/
sudo rm /var/www/certbot/.well-known/acme-challenge/test
curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: new.ikshowcase.site' http://<SERVER_IP>/.well-known/acme-challenge/test
```

期待する出力：`ok` / `401` / `404`

- 設定を読んで確認するのではなく、実際にファイルを置いて取れるかを見ている
- 一時ファイルの作成・確認・削除を一続きで行い、消えたことまで確認する（14節・16節と同じ形）

### 取得：本番を消費しない形で先に試す

```bash
sudo certbot certonly --webroot -w /var/www/certbot -d new.ikshowcase.site --dry-run
```

期待する出力：`The dry run was successful.`

- 練習用のサーバーに対して同じ手順を最後まで通す。実際の証明書は作られず、本番の上限を消費しない
- それでいて、チャレンジの経路は本番とまったく同じように試される
- 出典：https://letsencrypt.org/docs/rate-limits/
  - 同一の識別子の組に対する発行は7日間で5件まで
  - 検証の失敗は1時間あたり5件まで
  - 練習用の環境は大幅に緩い制限を持つ（制限が無いわけではない）
- 設定を誤ったまま本番で繰り返すと上限に達し、数日待たされる

成功した場合のみ、本番を実行する。

```bash
sudo certbot certonly --webroot -w /var/www/certbot -d new.ikshowcase.site
```

メールアドレス（`<EMAIL>`）と規約への同意を聞かれる。練習用と本番はそれぞれ別の口座として扱われるため、両方で聞かれる。

### 確認

```bash
sudo certbot certificates
sudo ls -l /etc/letsencrypt/live/new.ikshowcase.site/
curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: new.ikshowcase.site' http://<SERVER_IP>/
```

実測結果：

| 項目 | 値 |
|---|---|
| certbotの版 | 5.7.0 |
| 鍵の種類 | ECDSA |
| 有効期限 | 取得時点から89日 |
| live/の中身 | 4つのシンボリックリンク。実体はarchive/の`...1.pem` |
| サイトの応答 | 401（変化なし） |

最後の401が本節の完了条件である。証明書は取得したが、まだ適用していないことの確認になる。

実測：現時点でlive/の4ファイルは、すべて`archive/new.ikshowcase.site/...1.pem`へのシンボリックリンクである。

【注記（2026-10-24）】これは、2026-08-26 の時点（最初の取得の直後）の状態である。その後の更新で、実体は `2.pem` 以降に替わった（下の段落と37節）

更新のたびに実体が`2.pem` `3.pem`と増え、リンクだけが最新を指し続ける。37節で本番更新を実際に行い、確認済みである。Nginxにはリンクの側を書く。

### 運用上の重要な事実

出典：Let's Encryptは、期限切れの警告メールを送るサービスを2025年6月に終了している（https://letsencrypt.org/2025/06/26/expiration-notification-service-has-ended）

したがって、更新に失敗しても認証局は何も知らせない。検知手段は自前で用意する必要がある。

---

## 36. HTTPS の有効化

**目的**：443番を開き、証明書を適用し、80番を転送専用にする。

### 判断1：80番は「443番への転送」と「証明書の更新の通り道」だけを担う

80番の扱いには2案があった。

(a) 80番に来たものを全部443番へ転送する
(b) チャレンジだけ80番で受け、それ以外を転送する

どちらでも更新は成立する。認証局はリダイレクトを追い、その先の証明書を検証しないため（35節に記載、出典：https://letsencrypt.org/docs/challenge-types/ ）。

(b)を採る理由は、証明書を直すための道を、証明書に依存させないためである。(a)では更新の経路が443番を通る。443番に問題が起きているときに、その443番を経由して証明書を直すことになる。

3節（SSHを触る前に、SSHを経由しない復旧手段を確認する）と同じ形の判断である。

この経路は無人で、90日に一度しか走らない。失敗しても認証局は通知しない（35節に記載）。依存を1つ減らせるなら減らす。

### 判断2：Basic認証を80番から443番へ移す

80番は転送しかしないため、認証を置く意味がない。置けば、資格情報が暗号化されない経路で送られることになる。

33節に記録した、HTTPS化前は資格情報が経路上を平文で流れるという問題は、この移動によって解消する。

【注記（2026-10-31）】443番の Basic 認証も、7-9c で撤去した（33節の【追記（2026-10-31）】）。今は、どちらの番号にも認証は無い

### 判断3：443番の受け皿は ssl_reject_handshake を使う

80番では`return 444`（応答せず接続を閉じる）としたが、443番では同じ手が使えない。

暗号化の約束は、どの名前宛の要求かが分かるより先に始まる。444を返すには、その前に証明書を提示し終えている必要がある。証明書にはドメイン名が書いてあるため、無関係な相手に名前を渡すことになる。

実害は小さい（その名前は証明書を取った時点でCertificate Transparencyに載っており、隠しきれるものではない）。それでも、応答する理由がない相手のために応答を組み立てないという25節の判断を、443番でも通す。

- 実測：本番のNginxは1.28.3（`nginx -v`）
- 出典：`ssl_reject_handshake`はNginx 1.19.4以降で使用可能（https://nginx.org/en/docs/http/ngx_http_ssl_module.html ）

### 判断4：TLSの既定値は触らない

- 実測（`nginx -T`）：`ssl_protocols TLSv1.2 TLSv1.3`、`ssl_prefer_server_ciphers off`、`ssl_ciphers`は未設定（Nginxの既定）
- 古い版（SSLv3 / TLS1.0 / TLS1.1）は既に外れている
- 実測：有効化後に実際にネゴシエートされたのはTLSv1.3 / TLS_AES_256_GCM_SHA384
- 【注記（2026-10-24）】上の2つの実測は、2026-08-27 の時点のものである
- 出典：TLS 1.3では静的RSAと静的Diffie-Hellmanの暗号方式が削除され、公開鍵に基づく鍵交換はすべて前方秘匿性を提供する。RFC 8446："Static RSA and Diffie-Hellman cipher suites have been removed; all public-key based key exchange mechanisms now provide forward secrecy."（https://datatracker.ietf.org/doc/html/rfc8446 ）

16節（Ubuntuのphp.iniは既に本番向けだった）と同じ形である。変更が必要だろうという想定で始めず、まず実効値を見た結果、触る必要がなかった。

### 判断5：転送は301を使う

出典：仕様上は301も要求の種類と本文を保持することを求めているが、古いクライアントが誤ってGETに変えてしまう実装上の問題がある。308では保持が厳密に保証される。（https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/308 ）

それでも301を採るのは、平文の80番にPOSTが来た時点で既に事故だからである。要求の中身は暗号化されずに送られてしまっており、転送先で正しく再送されることに価値がない。

### 判断6：443番を開けるのはufwのみでよい

実測：ConoHaのセキュリティグループ`IPv4v6-Web`は、443番をIPv4・IPv6の両方で許可済み

【注記（2026-10-24）】このセキュリティグループの設定は、2026-08-27 の時点の記載である

8節に、ポートを開けるときはConoHaのセキュリティグループとufwの両方を確認する必要があると書いた。今回はConoHa側が既に開いており、確認したうえでufw側だけ触ったという記録である。

### 意図的に入れなかったもの

| 項目 | 理由 |
|---|---|
| HTTP/2 | 性能の話であり、このカードの対象ではない。役割を理解しないまま1行足すのは、1節でスタートアップスクリプトを避けた判断と矛盾する。7-3d-4へ → 解決：39節で導入した |
| ssl_session_cache | 実測：未設定。これも性能の話のため7-3d-4へ → 解決：39節で導入した |

### 手順

```bash
sudo ufw allow 443/tcp
sudo ufw status verbose
```

期待する出力：`443/tcp`がIPv4・IPv6の両方に`ALLOW IN`として並び、`22/tcp`は`LIMIT`のままであること。

`/etc/nginx/sites-available/default-deny`を次の内容に置き換える。

```nginx
# server_name が一致しなかったリクエストの受け皿。
#
# 80番：応答を返さずに接続を閉じる。
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name _;

    return 444;
}

# 443番：80番と同じ手が使えない。
# 暗号化の約束は、どの名前宛の要求かが分かるより先に始まるため、
# 444 を返すには、その前に証明書を提示し終えている必要がある。
# 証明書にはドメイン名が書いてあるので、名前を渡すことになる。
#
# ssl_reject_handshake は、暗号化の約束の段階で断るため何も渡さない。
server {
    listen 443 ssl default_server;
    listen [::]:443 ssl default_server;

    server_name _;

    ssl_reject_handshake on;
}
```

【写し（2026-10-24 に注記）】このブロックの `default-deny` は、本番の内容の写しで、正は本番にある。下の「本番と、このブロックを突き合わせる手段」は `portfolio` だけを扱う。突き合わせるときは、`sudo cat -n /etc/nginx/sites-available/default-deny` の出力とこのブロックを全文で比べる

`/etc/nginx/sites-available/portfolio`を次の内容に置き換える。

実測（2026-10-13）：本番の `/etc/nginx/sites-available/portfolio` の全文（`sudo cat -n` の出力）と、このブロックを1行ずつ突き合わせ、本番の文面に合わせた（コメント・空行・並びを含む）。突き合わせた後の差分は0件。ただし、画像とアイコンの location の後の空行は、本番では空白だけの行である（動作には関わらない）。

```nginx
# 80番は「443番への転送」と「証明書の更新の通り道」だけを担う。
#
# 認証を置かないのは、転送しかしないため。ここに認証を置くと、
# 資格情報が暗号化されない経路で送られることになる。
server {
    listen 80;
    listen [::]:80;

    server_name new.ikshowcase.site;

    # 証明書の取得・更新はこの経路だけを通る。
    # 443番を経由させないのは、証明書を直すための道を
    # 証明書に依存させないため（3節の復旧経路の考え方と同じ）。
    location ^~ /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    # $host を使えるのは server_name が完全一致だからである。
    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;

    server_name new.ikshowcase.site;

    # fullchain.pem はサーバー証明書と中間証明書を連結したもの。
    # いずれも live/ のリンク側を指す（更新のたびに実体が入れ替わるため）。
    ssl_certificate     /etc/letsencrypt/live/new.ikshowcase.site/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/new.ikshowcase.site/privkey.pem;

    # 2回目以降の訪問で、暗号化の約束を短縮できる。
    ssl_session_cache   shared:SSL:10m;
    ssl_session_timeout 1h;

    # ドキュメントルートは public/ を指す。
    # これにより .env / app/ / vendor/ は Nginx から到達できない。
    root /var/www/portfolio/public;
    index index.php;

    charset utf-8;

    # Nginx のバージョンをレスポンスヘッダとエラーページから隠す
    server_tokens off;

    # 圧縮の対象。text/html は Nginx が常に圧縮するため書かない。
    # 現れていない種別（text/javascript など）も含めているのは、
    # 書きすぎの代償がゼロである一方、書き漏らしは黙って無圧縮になるため。
    # 画像（image/png など）は既に圧縮されており、縮まないので含めない。
    gzip_types
        text/css
        text/plain
        text/xml
        text/javascript
        application/javascript
        application/json
        application/xml
        image/svg+xml;

    # 中間のキャッシュが、圧縮版と非圧縮版を取り違えないようにする
    gzip_vary on;

    # 小さいものは圧縮しても縮まない（ヘッダの分で増えることもある）
    gzip_min_length 256;

    # 既定は 1。このサーバーは負荷に余裕があるため上げる。
    gzip_comp_level 5;

    # ブラウザへの依頼。サーバー側では潰せないものだけをここに書く。
    # always を付けるのは、既定では成功時の応答にしか付かないため。
    # このサイトは 401 を多く返すので、付けないと大半の応答に乗らない。
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header X-Frame-Options "DENY" always;
    add_header Strict-Transport-Security "max-age=31536000" always;


    # ビルド成果物は、ファイル名が内容から算出されている。
    # 内容が変われば名前も変わるため、期限を無限にしてよい。
    #
    # 【注意】add_header は、この location に1つでも書くと
    # server ブロックの add_header が継承されなくなる。しかも黙って消える。
    # したがって、必要なヘッダをここにも書き直している。
    location ^~ /build/ {
        add_header Cache-Control "public, max-age=31536000, immutable" always;
        add_header X-Content-Type-Options "nosniff" always;
        add_header Referrer-Policy "strict-origin-when-cross-origin" always;
        add_header X-Frame-Options "DENY" always;
        add_header Strict-Transport-Security "max-age=31536000" always;
    }

    # 画像は名前にハッシュが無いため、期限を7日にとどめ、immutable は付けない（39節）。
    # add_header ではなく expires で付ける。location に add_header を書くと、
    # server のセキュリティのヘッダが継承されなくなるため（39節・判断5）。
    # ファイルが無ければ Laravel に回さず、Nginx が404を返す。
    location /images/ {
        expires 7d;
        try_files $uri =404;
    }

    # 決まったパスで取りに来るアイコンは、同じ名前のまま差し替えるため、
    # 使う前に毎回確かめさせる（40節）。返し方は location / と同じ。
    location = /favicon.ico {
        expires -1;
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /apple-touch-icon.png {
        expires -1;
        try_files $uri $uri/ /index.php?$query_string;
    }
    
    # 静的ファイルが実在すればそれを返し、なければ index.php に渡す
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    # PHP は PHP-FPM に渡す
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php-fpm.sock;
        fastcgi_read_timeout 60s;
    }

    # ドットファイルへのアクセスを拒否する。
    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

【注記（2026-10-31）】7-9c で、Basic 認証の3行を本番から消し、このブロックからも消した（33節の【追記（2026-10-31）】）。消した3行は次のとおり（`add_header` の3行と空行の後にあった）。

    # 公開前の暫定措置。中身が揃い apex へ切り替える 7-9 で外す。
    auth_basic "Restricted";
    auth_basic_user_file /etc/nginx/.htpasswd;

消した後、本番の全文（人が `sudo cat` で出したもの）とこのブロックを `diff` で全文比べ、差分は0件だった（2026-10-31。空白だけの行も含めて一致した）。**突き合わせた日：2026-10-31。** ブロックの中の「このサイトは 401 を多く返すので、付けないと大半の応答に乗らない」は、本番のコメントの写しなので残す。撤去の後は 401 を多く返すことは無いが、`always` を付ける理由（成功以外の応答にもヘッダを乗せる）は変わらない

【注記（2026-11-02）】7-9e で、人が本番の `server` と `/build/` の `add_header X-Frame-Options "DENY" always;` の直後に、`add_header Strict-Transport-Security "max-age=31536000" always;` を1行ずつ足した。このブロックにも同じ2行を足した。判断は39節の【追記（2026-11-02）】。

あわせて、このブロックの `location = /apple-touch-icon.png { … }` の後の行を、空の行から**空白4つだけの行**に直した（本番と同じ。人の判断、2026-11-02）。Markdown を編集すると行末の空白が消えやすいので、ここに書いておく。消えると、下の `sha256sum` が一致しなくなる。

**突き合わせた日：2026-11-02。** 人が `sudo cat` で出した全文と `diff` で比べ、差分は0件だった。さらに、人が本番で出した `sudo sha256sum /etc/nginx/sites-available/portfolio` の値と、このブロックから取り出したファイルの値が一致した（どちらも `ae001ef557e2f7d1c613db134a468d0f1fb313e905077efa5fc5381c47ed82e2`）。

【注記（2026-11-02）】上の 2026-10-31 の「空白だけの行も含めて一致した」は、誤りだった見込みである。HSTS を入れる前の本番の控えは 5,301 バイトで、10-31 に貼られた全文から作った写しは 5,297 バイトだった。差の4バイトは、上の空白4つだけの行と合う。10-31 の写しは、貼り付けで行末の空白が落ちた形で、その写しとの一致だったと読む（大きさの差からの推測）。2026-10-13 の実測（このブロックの上）は、この行を空白だけの行と書いていた

```bash
sudo nginx -t
sudo systemctl reload nginx
```

`nginx -t`は証明書のファイルも実際に開く。パスが誤っていればここで止まる。通ってからreloadする。

**画像とアイコンの location を足した**（7-7d、2026-10-13）。判断は39節の判断2 と判断5 に置く。実測（2026-10-13）：変更の前（12:46 JST）と後（12:56 JST）に、8つの URL の応答ヘッダを `curl -sI` で測った。

- 変更後、`/images/` の下の画像に `Cache-Control: max-age=604800`、`/favicon.ico` と `/apple-touch-icon.png` に `Cache-Control: no-cache` が付いた
- 8つすべてに、セキュリティのヘッダ3つが残った
- `/build/` の下、トップのページ、`/favicon-v1.svg` の応答は変わらなかった
- 存在しない画像のパスは、Laravel のエラーページではなく、Nginx の404を返すようになった
- `/images/` の下のドットファイル（`.gitkeep`）は、変更の前後とも 403 だった

**画像の location に `^~` を付けない理由**（7-7d）：`^~` を付けると、`/images/` の下では正規表現の location が調べられなくなる（出典：nginx.org の `ngx_http_core_module` の `location` の文書。https://nginx.org/en/docs/http/ngx_http_core_module.html#location ）。そうなると、ドットファイルを拒否する location が `/images/` の下で効かなくなり、`/images/` の下の `.gitkeep` が読めるようになる。`^~` が無ければ正規表現が先に調べられ、ドットファイルの拒否と `.php` の扱いは、画像の location を足す前と同じになる。本番のファイルには、この理由のコメントが無い（足すときに入らなかった）ため、ここに書く。

**本番のファイルに無い説明**（このブロックの以前の記録にあったコメント。本番に合わせたときにブロックから外し、ここに移した）

- 80番のブロック：`$host` を使えるのは `server_name` が完全一致だからである。受け皿のように任意の名前を受けるブロックで `$host` を使うと、相手が名乗った文字列をそのまま転送先に書くことになる（7-3d-2b）
- `ssl_certificate` に `cert.pem` を指定すると中間証明書が欠け、一部の環境で検証に失敗する。そのため `fullchain.pem` を指している（7-3d-2b）
- HTTP/2、暗号化の約束の再利用、圧縮、セキュリティのヘッダの判断と実測は、39節にある（7-3d-4）
- `/build/` の下のビルド成果物は、ファイル名に内容のハッシュを含むため、期限を無限にできる（39節）。`add_header` は location に1つでも書くと server の側が継承されないため、`/build/` の location に必要なヘッダを書き直している（39節・判断5）（7-3d-4）

**本番と、このブロックを突き合わせる手段**（7-7d）

```bash
sudo cat -n /etc/nginx/sites-available/portfolio
```

出力を、このブロックと**全文で**比べる（行番号を除いて `diff` にかけるなど）。語で絞る `grep`（`listen`・`location` などを含む行だけを出すもの）は、「見たい行があるか」の確認であり、「一致するか」の確認には使えない。比べなかった行の食い違いを見逃すためである。

実測（2026-10-13）：7-7d で設定を変える前に、語で絞る `grep` で突き合わせ、食い違いは無いと判断した。変えた後に全文で比べたところ、指令2つ（`fastcgi_read_timeout 60s;` と、画像とアイコンの location）と、多数のコメント・並びが食い違っていた。指令の食い違いは、2026-09-27 に本番に足した `fastcgi_read_timeout 60s;` を、このブロックに足していなかったものである。コメントの食い違いは、7-3d-4 以降に生じたと読める（本番のコメントは、手順書と git の履歴に無い）。

本番の設定が正で、このブロックは写しである。写しは手で合わせるしかない（41-12）。

【追記（2026-11-02）】全文の比較に加えて、指紋（`sha256sum`）でも比べる。貼り付けを通らないので、行末の空白が落ちない。本番で次を出す。

```bash
sudo sha256sum /etc/nginx/sites-available/portfolio
```

リポジトリの側では、このブロックの中身だけを取り出して、同じ指紋を出す（macOS は `shasum -a 256`、Linux は `sha256sum`）。

```bash
awk '/^`\/etc\/nginx\/sites-available\/portfolio`を次の内容に置き換える。$/{f=1;next} f&&/^```nginx$/{g=1;next} g&&/^```$/{exit} g' docs/server-setup.md | shasum -a 256
```

2つの値が同じなら、全文が一致している。違えば、どこが違うかは指紋では分からないので、全文の `diff` で探す。実測（2026-11-02）：このコマンドで、本番と同じ値が出た（上の【注記（2026-11-02）】）

【判断（2026-11-08）】**Nginx の設定の正は、本番のサーバーのままにする。このブロックは写しのまま**（7-10c、人）。

- 理由（人）：開発者が1人で、サーバーの上で常に動いている設定を正とすべき。リポジトリを正にしても、サーバーとのずれは起きうる。そのとき「リポジトリが正しい」と思い込むと、サーバーの上の問題に気づけなくなる
- 理由（補足）：今のデプロイの経路では `/etc/nginx/` に書けない（30節。`bin/deploy.sh` は sudo を使わず、CI の鍵は `command=` でそのスクリプトしか動かせない）。設定を置くのも `nginx -t` を通すのも人の手で、変える作業は実際にはサーバーの上で始まる
- 変える流れは、この節の「設定を変えるとき」

| 判断を支えるもの | 再検討の条件 | 気づく経路 |
| --- | --- | --- |
| 開発者が1人 | 開発者が増えたとき | 増やすのは本人 |
| サーバーへ置くのは人の手 | 設定をサーバーへ自動で置く経路を作るとき | 作るのは本人 |
| 写しと本番を手で合わせられている | このサーバーに他のプロジェクトの設定を足すとき（7-10f） | 7-10f で扱う 【更新（2026-11-11）】他のプロジェクトを載せるときに見直す判断の一覧は、リポジトリの外にある（7-10f）。このサーバーに他のプロジェクトの設定を足す作業の中で、人が気づく |

**`location ~ \.php$`のブロックに`fastcgi_read_timeout 60s;`を明示している**（2026-09-27に追加）。**値はNginxの既定値と同じであり、変えるために書いたのではない。** 上の設定のブロックへの反映は、2026-10-13（7-7d）に行った。

**書いた理由**：実測（2026-09-27）：明示する前は`/etc/nginx/`のどこにもこの設定が無く、**Nginxの既定値に依存していた。** その既定値はこちらの管理下になく、**変わっても気づく経路が無い。** そして16節のタイムアウトの順序は、この値が60秒であることの上に立っている。**書いておけば、こちらの管理下に入る。**

### 検証

サーバー上（IPv6側）：

```bash
curl -s -o /dev/null -w '%{http_code}\n' -g 'http://[::1]/'
curl -sk -o /dev/null -w '%{http_code}\n' -g 'https://[::1]/'
curl -s -o /dev/null -w '%{http_code}\n' -g -H 'Host: new.ikshowcase.site' 'http://[::1]/'
```

期待する出力：`000` / `000` / `301`

作業端末から（`<USER>`は実際の値に置き換える）：

```bash
curl -s -o /dev/null -w '%{http_code}\n' -u '<USER>' https://new.ikshowcase.site/
curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' http://new.ikshowcase.site/
curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: new.ikshowcase.site' http://<SERVER_IP>/.well-known/acme-challenge/test
curl -s -o /dev/null -w '%{http_code}\n' http://<SERVER_IP>/
curl -sk -o /dev/null -w '%{http_code}\n' https://<SERVER_IP>/
```

期待する出力：

| | 期待値 | 意味 |
|---|---|---|
| 1 | `200` | httpsでサイトが見える |
| 2 | `301 https://new.ikshowcase.site/` | 80番が転送している |
| 3 | `404` | 更新の通り道が生きている（認証を通っていない） |
| 4 | `000` | 80番の受け皿（444） |
| 5 | `000` | 443番の受け皿。証明書を出さずに断っている |

【注記（2026-10-31）】この検証は、Basic 認証があったときのもの。7-9c で認証を撤去した後は、1 の `-u` は要らない（33節の【追記（2026-10-31）】）

証明書の連鎖の確認：

```bash
echo | openssl s_client -connect new.ikshowcase.site:443 -servername new.ikshowcase.site 2>/dev/null | grep -E 'New,|Verify return code'
```

期待する出力：

```
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
    Verify return code: 0 (ok)
```

実測：openssl s_clientの出力で`Verify return code: 0 (ok)`を得た。

推測：opensslは既定で中間証明書を自動取得しないため、この結果は「こちらが中間証明書まで正しく提示できている」ことを示すと理解している。未確認。同様に、ブラウザで表示できることが同じ証明にならない（ブラウザが中間証明書を保持している場合がある）という点も推測である（6-2：「動いている」を証明に使わない）。

### 設定を変えるとき（2026-11-08 に足した。7-10c）

本番の `/etc/nginx/sites-available/portfolio` を変えるときの流れ。7-7d（2026-10-13）・7-9c（2026-10-31）・7-9e（2026-11-02）の3回、この流れで行った。文面とコマンドは、7-9e の当日の手順（作業の記録。リポジトリの追跡の外）から写した。控えの名前は、7-7d・7-9c と同じ `portfolio.bak` にした（7-9e は `portfolio.bak-hsts`）。

【更新（2026-11-08）】次の3つを足した（7-10c）。

- 段1「変える前に、写しと本番を突き合わせる」を足した。これに合わせて、後の段の番号を1つずつ送った
- 控えの名前を、日付を入れた形（`portfolio.bak-年月日`）にした。固定の名前だと、次に変えるときに前の控えを上書きするため。上の `portfolio.bak`・`portfolio.bak-hsts` は、3回で使った名前として残す
- 終わりに、`default-deny` を変えるときの1文を足した

0. **今の状態を見る**（手元のターミナル）。変えた後と比べるため、変える前の応答を見ておく（7-7d は応答ヘッダを8つの URL で、7-9e はヘッダを見た）

   ```bash
   curl -sI https://new.ikshowcase.site/
   ```

1. **変える前に、写しと本番を突き合わせる**（7-10c で足した段。まだ実行していない）。本番の指紋を取り、この節の写しの指紋と比べる

   ```bash
   sudo sha256sum /etc/nginx/sites-available/portfolio
   ```

   写しの側の指紋は、上の「本番と、このブロックを突き合わせる手段」の `awk … | shasum -a 256` で出す。**違っていれば、変える前に、写しを本番に合わせる。** 先に全文を比べて、どこがずれているかを記録してから合わせる。理由：7-7d で、変えようとしたときに写しと本番がすでに食い違っていた。変える前に突き合わせないと、変えた後の突き合わせで、どこからずれたのかが分からない

2. **控えを取る**（本番）。控えの名前に、その日の日付を入れる

   ```bash
   bak=/etc/nginx/sites-available/portfolio.bak-$(date +%Y%m%d)
   sudo cp -p /etc/nginx/sites-available/portfolio "$bak"
   ls -l /etc/nginx/sites-available/
   ```

   期待：`portfolio` と `portfolio.bak-年月日` が、同じ大きさで並ぶ。控えは `sites-available` にあり、`sites-enabled` には無いので、読み込まれない。

   この後の段は、同じシェルで続ける（`$bak` を使う）。シェルを閉じたときは、`ls -l /etc/nginx/sites-available/` で控えが1つだけであることを見てから、次で `bak` を設定し直す。

   ```bash
   bak=$(ls -d /etc/nginx/sites-available/portfolio.bak-* | tail -n 1)
   echo "$bak"
   ```

3. **変える**（本番）。変える中身ごとに、行を文字列で指定して変える（7-9e は `sed` で行を足し、7-9c は1行ずつ文字列を指定した `sed` で消した。33節）。変える前に、該当の行がいくつあるかを `grep` で見て、期待と違えばここで止める（7-9e）。コマンドは、本番の写しで同じ文面のまま先に試しておく（7-9e）

4. **控えと `diff` で、変えた行を見る**（本番）

   ```bash
   diff "$bak" /etc/nginx/sites-available/portfolio
   ```

   期待：変えた行だけが出る。**これ以外の行が出たら、reload せずに「戻す」へ。**

5. **設定を確かめて、反映する**（本番）。確かめと反映は、別々に貼る。まとめて貼ると、`nginx -t` が失敗しても `reload` まで走るため

   ```bash
   sudo nginx -t
   ```

   期待：`syntax is ok` と `test is successful`。**失敗したら、次へ進まずに「戻す」へ。**

   ```bash
   sudo systemctl reload nginx
   systemctl is-active nginx
   ```

   期待：`active`。

6. **外から確かめる**（手元のターミナル）。0 と同じ手段で、変えたことが効いていることと、ほかが変わっていないことを見る。そのあと、ブラウザでトップを開いて表示されることを見る

7. **控えを消す**（本番。6 の確かめが済んでから）

   ```bash
   sudo rm "$bak"
   ls -l /etc/nginx/sites-available/
   ```

   期待：`portfolio.bak-年月日` が無い。

8. **この節の写しを直し、突き合わせる**：上の設定のブロックを本番に合わせ、上の「本番と、このブロックを突き合わせる手段」で、全文の比較と `sha256sum` の両方で一致を見る（7-9e。7-7d と 7-9c は全文の比較だけだった）

**戻す**（4・5 で止めたとき、または 6 が期待と違うとき。本番。2 と同じシェルで）

```bash
sudo cp -p "$bak" /etc/nginx/sites-available/portfolio
diff "$bak" /etc/nginx/sites-available/portfolio
sudo nginx -t
```

期待：`diff` は何も出さない。`nginx -t` は成功。続けて、次を行う。

```bash
sudo systemctl reload nginx
```

そのあと、6 と同じ手段で外から確かめる。戻す段は、3回のうち 7-9e の当日の手順にだけあった（写しの上で `cp` と `diff` を試した。本番では使っていない）。

`/etc/nginx/sites-available/default-deny` を変えるときも、同じ流れを使う（ファイルの名前を読み替える）。ただし `default-deny` の写しには指紋の記録が無く、突き合わせは全文の比較だけである（この節の上、`default-deny` のブロックの【写し】の注記）。この流れで `default-deny` を変えたことは、まだ無い。

---

## 37. 更新を確実にする

**目的**：証明書の更新が、無人で確実に行われる状態にする。

### なぜ更新後の処理が要るのか

推測：Nginxは、起動したときと再読み込みしたときにしか証明書ファイルを読まないと理解している。hookが働くことは実測したが、hookが無い場合に古いままになることは確かめていない。

したがって更新が成功しても、再読み込みしなければ古い証明書を提示し続ける。期限が切れると、ブラウザは全面に警告を出し、利用者が明示的に無視する操作をしない限り先へ進めない。

サーバーは正常、サイトも正常、それでも誰も入れない。これが証明書の期限切れという障害の姿である。

### 判断1：deploy hookは/etc/letsencrypt/renewal-hooks/deploy/に置く

3つの書き方があるが、次の理由でこの方法を採る。

- 更新設定ファイル（`new.ikshowcase.site.conf`）はcertbotが管理しているファイルである。7節で`50-cloud-init.conf`を編集せず`10-hardening.conf`を作り、16節で`php.ini`を編集せず`99-hardening.ini`を作ったのと同じ形にする
  - 実測：更新設定ファイルには`version = 5.7.0`や`[acme_renewal_info]`の`ari_retry_after`など、取得時にこちらが指定していない値が書かれている。certbotがこのファイルを書き込んでいることの証拠である
- 証明書が増えても、同じ仕組みが自動的に働く

### 判断2：練習だけでなく、本番で一度実際に更新する

- 実測：`certbot --help all`により、`--dry-run`ではdeploy hookが走らないこと、`--run-deploy-hooks`を付ければ走らせられることを確認した
- 実測：`--dry-run --run-deploy-hooks`の出力に、hookが実行された旨の行は現れなかった。指定しているので走ったはずだが、表示されないだけかどうかは未確認（推測）
- したがって、練習実行だけでは「hookが働くこと」を確かめられない
- 3節と同じ判断である。備えは、存在することではなく、動くことを確認済みであることを指す
- 代償：発行の枠を1回消費する（出典：同一の識別子の組に対して7日で5件。https://letsencrypt.org/docs/rate-limits/ ）

### 判断3：検知は「残り日数が閾値を下回っていないか」を見る

「更新が失敗したこと」を直接見るのは難しい。失敗の形が一通りではないためである。

代わりに、「更新が成功していれば起きないこと」を見る。

出典：ARIにより更新は期限の約30日前から始まるため、残りが20日を切っていれば、何かが起きている。失敗の種類を問わず、結果だけで判定できる（https://letsencrypt.org/2026/02/24/rate-limits-45-day-certs ）。

3節で、備えは原因ではなく結果（入れない状態）に対して設計するとしたのと同じ考え方である。

【この閾値は、いまの有効期間に紐づいている】

出典：90日の証明書は約60日目に更新される想定である（＝期限の約30日前）。（https://letsencrypt.org/2026/02/24/rate-limits-45-day-certs ）

有効期間が短くなると、更新が始まる時期も前倒しになるため、この閾値は成り立たなくなる。

| 時期 | 有効期間 | 更新が始まる時期 | 閾値20日は |
|---|---|---|---|
| 現在 | 90日 | 期限の約30日前 | 妥当 |
| 2027-02-10 以降 | 64日 | 期限の約21日前 | ほぼ常に発火する |
| 2028-02-16 以降 | 45日 | 期限の約15日前 | 常に発火する |

【注記（2026-10-24）】表の「現在」は、2026-08-28 の時点である。見直しの期限は台帳 41-6 にある

鳴りっぱなしの警告は無視されるようになる。本節が「静かでいられることまで確認する」とした理由が、そのまま失われる。2027-02-10より前に閾値を見直すこと。

### 判断4：通知の経路を新しく作らず、既にある動作に相乗りさせる

- メールを送る手段がまだ無い（7-5で整える）
  - 【注記（2026-10-24）】これは、2026-08-28 の時点の記載である。その後、7-5 でメールの送信を整え、2026-09-23 から本番で送っている（19節）。通知を作らないことは、この節の下の「通知（メール送信）を作らないという判断」で改めて決めている
- 外部の監視サービスは依存を増やす（32節でESMを避けた判断と衝突する）
- したがって、ログイン時の表示と**月次の手動更新（40節）**の両方に載せる
- 9節で、気づいたら手動で再起動する運用は続かないと判断したのと同じ思想である。新しい習慣を作らず、既にある動作に乗せる

### 判断5：検知の仕組みが黙って死ぬ経路を作らない

- スクリプトは755とする。ログイン時の仕組みが権限の不足をどう扱うかを確認していないため、確実に走る側へ倒している。中身に秘密は無いため、この選択に代償はない
- 証明書が読めないときも黙らず「確認できません」と表示する
- 「何も出ない」が「異常なし」と「仕組みが壊れている」の両方を意味する状態を避ける
- この判断の根拠となる実測は、hookの失敗がcertbotの終了コードには現れないという発見である（詳細は「手順」のdeploy hookの項を参照）。「黙ってはいないが、まとめの行と終了コードには現れない」という中間的な状態が実在する

### 手順

deploy hookを置く。

```bash
sudo mkdir -p /etc/letsencrypt/renewal-hooks/deploy

sudo tee /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh > /dev/null <<'EOF'
#!/bin/sh
# 証明書が実際に更新されたときだけ実行される。
#
# Nginx は起動時と再読み込み時にしか証明書ファイルを読まない（推測）。
# hook が働くことは実測したが、hook が無い場合に古いままになることは
# 確かめていない。この一行が無いと、更新が成功しても古い証明書を
# 提示し続けると考えている。
set -e
systemctl reload nginx
EOF

sudo chown root:root /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
sudo chmod 750 /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
ls -l /etc/letsencrypt/renewal-hooks/deploy/
```

【写し（2026-10-24 に注記）】`reload-nginx.sh` は、本番に書いた内容の写しで、正は本番にある。突き合わせるときは、`sudo cat /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh` の出力と、このブロックの `EOF` までの中身を全文で比べる

期待する出力：`-rwxr-x--- 1 root root ... reload-nginx.sh`

実測：deploy hookを意図的に失敗させ（`exit 1`だけのスクリプトを置き）、`certbot renew --dry-run --run-deploy-hooks`を実行した結果、次の3つが分かった。

- 出力に`Hook 'deploy-hook' reported error code 1`が現れる（失敗は報告される）
- しかし全体の結果は`Congratulations, all simulated renewals succeeded`のまま
- 終了コードは0

したがって`set -e`には意味がある。hookの中でコマンドが失敗したとき、その事実はcertbotの出力に現れる。

ただし、hookの失敗はcertbotの成否としては扱われない。終了コードが0である以上、`systemctl status snap.certbot.renew.service`は常に成功と記録し続ける。タイマーの記録は、この失敗の検知には使えない。

これが、検知の仕組みで「サーバーが提示している証明書」を見ている理由である。certbotが何と言おうと、終了コードが何であろうと、反映されていない状態を外から捕まえられる。

推測：実行権が無いとcertbotはこのファイルを無視すると理解している。

実測：hookの実行権を外して`certbot renew --dry-run --run-deploy-hooks`を実行したところ、出力は実行権があるときと完全に同一だった。

つまりcertbotの出力からは、hookが実行されたかどうかを判定できない。hookが働いていることを知る手段は、外部から証明書を観測することだけである。本節で本番の更新を一度行い、シリアルを照合した理由がここにある。

なお、成功時にhookの実行を示す行は出ない。上の実測から、certbotはhookの失敗のみを報告する設計だと考えられる（推測）。

いずれにせよ、出力からhookの実行の有無は判定できない。実行権を外した場合の出力も、実行権がある場合と同一だった。

検知の仕組みを置く。

【修正（7-3d-2c内）】当初、検知の仕組みは`cert.pem`というファイルを読んでいた。

これでは、いちばん見逃してはいけない失敗を見逃す。

deploy hookが失敗した場合、ファイルは新しくなるが、Nginxは古い証明書を提示し続ける。ファイルを見ていると「残り89日、異常なし」と判定し、サーバーの証明書が期限切れになるまで警告が出ない。

本節で「シリアルはファイルではなくサーバーが提示するものを見る」と判断しておきながら、検知の仕組みには同じ判断を適用していなかった。

スクリプトを次の内容に差し替える。

```bash
sudo tee /etc/update-motd.d/99-cert-expiry > /dev/null <<'EOF'
#!/bin/sh
# サーバーが実際に提示している証明書の残り日数を確認する。
#
# ファイル（cert.pem）ではなく提示内容を見る理由：
# 更新が成功しても、Nginx への反映（deploy hook）が失敗した場合、
# ファイルだけが新しくなり、提示されるのは古い証明書のままになる。
# ファイルを見ていると、その状態を見逃す。
#
# 更新は ARI により期限の約30日前から試行されるため、
# 残りが20日を切っていれば、更新か反映のどちらかが失敗している。
#
# 閾値 20 日は、確認の間隔より大きいことを前提にしている。
# 確認は、カレンダーに登録した毎月 1 日と 17 日のログイン（間隔は最大 16 日）。
# 間隔が 20 日を超えると、警告が出る窓を飛び越える日付が生じ、
# 証明書が切れたまま最大 9 日間サイトが止まる。
# 閾値と確認の間隔は、どちらかを変えるときにもう一方も見直すこと。

# HOST はここに直接書いている。公開するホスト名を変えるときは、
# この値も変えること。変え忘れると、別のホストの証明書を見て
# 「正常」と判定する。
HOST=new.ikshowcase.site
THRESHOLD_DAYS=20

PEM=$(echo | openssl s_client -connect 127.0.0.1:443 -servername "$HOST" 2>/dev/null | sed -n '/BEGIN CERTIFICATE/,/END CERTIFICATE/p')

if [ -z "$PEM" ]; then
    printf '\n *** 証明書を取得できません（%s に対して TLS が確立できません）***\n\n' "$HOST"
    exit 0
fi

if ! printf '%s\n' "$PEM" | openssl x509 -noout -checkend $((THRESHOLD_DAYS * 86400)) >/dev/null 2>&1; then
    END=$(printf '%s\n' "$PEM" | openssl x509 -noout -enddate | cut -d= -f2)
    printf '\n *** サーバーが提示している証明書の残りが %s 日を切っています（期限: %s）***\n' "$THRESHOLD_DAYS" "$END"
    printf ' 自動更新、または更新後の Nginx への反映が失敗している可能性があります。\n'
    printf ' 確認: sudo certbot certificates\n'
    printf '       echo | openssl s_client -connect 127.0.0.1:443 -servername %s 2>/dev/null | openssl x509 -noout -enddate\n\n' "$HOST"
fi
EOF

sudo chown root:root /etc/update-motd.d/99-cert-expiry
sudo chmod 755 /etc/update-motd.d/99-cert-expiry
```

【写し（2026-10-24 に注記）】`99-cert-expiry` は、本番に書いた内容の写しで、正は本番にある。突き合わせるときは、`cat /etc/update-motd.d/99-cert-expiry` の出力と、このブロックの `EOF` までの中身を全文で比べる（下の検証の `grep` は `HOST` と `THRESHOLD_DAYS` の2行だけを見る）

番号を99-にするのは、既存のスクリプトが98-までであり、最後に表示させるためである。

**閾値と、確認の間隔の関係**

**この検知は、ログインしたときにしか目に入らない。したがって、確認の間隔が警告の窓より長いと、窓を飛び越える期限の日付が生じる。**

| 項目 | 値 |
| --- | --- |
| 警告が出る窓（閾値） | 20日 |
| 確認の間隔（毎月1日と17日のログイン） | 最大16日 |

**16日 < 20日 であるため、どの期限の日付でも、必ず窓の中で1回はログインする。**

**従来の毎月15日のみ（間隔は約31日）では、この関係が成り立っていなかった。** 期限を E とすると、ログインが E-21 に落ちた場合に警告は出ず、次のログインは E+9 になる。**証明書が切れたまま最大9日間サイトが止まる経路が存在した。**

**閾値を上げてもこの穴は塞がらない。** 更新は ARI により期限の約30日前から試行されるため、**閾値を31日以上にすると正常な更新のたびに鳴る。** 鳴ることが常態になれば、鳴っていることは情報を持たなくなる。**塞げるのは間隔のほうだけである。**

**変更後の最悪の場合**：残り21日のときにログインすると警告は出ず、次のログインは最大16日後である。**したがって、期限の5日前に気づくのが最悪の場合になる。5日で更新の失敗を直せるかは検証していない。**

**閾値を変えるとき、または確認の間隔を変えるときは、必ずもう一方も見直すこと。** 片方だけを変えても、その場では何も起きない。**次に更新が失敗するまで、穴が開いたことに気づく経路が無い。**

**通知（メール送信）を作らないという判断**

**更新の失敗をメールで知らせる仕組みは作らない。確認の間隔を短くすることで、同じ結果を得ている。**

**理由**

**通知をサーバー上に作ると、通知自身が黙って死ぬ経路の検討が新たに発生する。** そしてその死を検知する手段を作れば、その手段が死ぬ経路が発生する。**この連鎖に入らないことを選んだ。**

**そして、最も重い事態では、通知は役に立たない。** サーバーが落ちればサイトは止まり、同時に通知も出ない。**「何も届かない」は「何も起きていない」と区別できない。** 通知を作っても、この非対称は解けない。

**このサイトは用途が限定的なポートフォリオである。** 独立した検知系を持ち続ける代償に見合わないと判断した。**不特定多数が利用するもの、または事業として運用するものであれば、判断は変わる。**

**この判断によって、サーバー上に恒久的に存在するものは1つも増えていない。**

**受け入れた穴**

| 穴 | 扱い |
| --- | --- |
| **確認は人が行う。** カレンダーを見落とす、体調で飛ばす経路がある。**飛ばしたこと自体はどこにも残らない** | 受け入れる。**確認を飛ばした月があった場合は、この設計を見直すこと** |
| **月次の作業が年12回から24回になる** | 受け入れる。**1日の確認はログインして表示を読むだけでよい。アップデート等は17日にまとめる** 【注記（2026-11-03）】1日にも、Google 検索での見え方（7-9d）と、サイト・転送・ロリポップの apex の証明書・依存の脆弱性の確かめ（7-9f）を足した（40節の【追記】）。アップデートなどを17日にまとめることは変わらない |
| **ログインしても表示を読み飛ばす経路** | 受け入れる。番号を99-にして最後に出す以上の対処はしない |
| **この検知そのものが黙って死ぬ経路**（motd が無効になる、実行権限が変わる、`openssl` が変わる） | 受け入れる。**正常時に沈黙する設計を壊さない。** 生きていることの確認は 41-6 の項目で行う |
| **期限の5日前に気づいた場合、5日で直せるかは未検証** | 受け入れる。実際に起きたときに測る |

【追記（2026-11-03）】7-9f で、サーバーの外の監視（外の監視のサービス、GitHub の予定の実行）を調べたうえで、使わないと決めた（人）。

- 上の理由のうち「サーバーが落ちれば、通知も出ない」は、サーバーの外の監視には当てはまらない。「通知の仕組み自身が黙って死ぬ」は、外のサービスにも当てはまる（無料の枠の打ち切り、GitHub の予定の実行は公開のリポジトリで60日活動が無いと止まる。2026-11-03 に公式の文書で確かめた）
- 代わりに、サイトが開けること・apex と `www` の転送・ロリポップの apex の証明書の期限・依存の脆弱性を、40節の月次の点検（毎月1日・17日）で人が確かめる。`new.ikshowcase.site` の証明書の検知（この節）は今のまま
- 人の理由：「最大16日気付けないが、今のところ問題なし。エンジニアとして対外的に活動する際にサイトが動いていればいいため」
- **再検討の条件：不特定多数を相手にサイトを常駐させることが必要になったとき**（上の「事業として運用するものであれば、判断は変わる」と同じ向き）

**無料プランの送信上限について**：**通知を作らない判断により、このカードでは検討の対象から外れた。** メールの送信量との関係は、Resend のキーの棚卸しを行うカードで扱う。

【追記（2026-11-06）】Resend の無料プランの上限を、公式の案内で確かめた（2026-11-06）。1日100通・1か月3,000通・ドメイン3。1日の枠は UTC の0時に戻る。**上限はアカウントの全体で数える**（受信したメールも同じ枠に数え、宛先・CC・BCC の1人ごとに1通と数える）。出典：https://resend.com/docs/knowledge-base/account-quotas-and-limits 、https://resend.com/pricing 。ドメインをまたいで枠を分け合うことは https://resend.com/changelog/three-domains-on-the-free-tier （「Your team's quotas are shared automatically across all domains.」）。**上限を超えたときの扱いと、SMTP で返す応答は、公式の案内に書かれていない**（2026-11-06）。

- 判断：受け入れる（7-10a）。理由：問い合わせの量は少なく、送信には1分に3回の上限（`routes/web.php` の `throttle:3,1`）・ハニーポット・時間のトラップ（`ContactRequest`）がある。超えた場合は、コードの上では送信の失敗として捕まえ、汎用の枠の文面とログに出る（実際に超えて確かめてはいない。台帳 41-7）
- 受け入れた穴：迷惑な送信に1日の枠を使い切られると、その日の正当な問い合わせが送れない
- 再検討の条件：ログに、上限を超えたことによる送信の失敗が出たとき／同じ Resend のアカウントを他のプロジェクトで使うとき
- 気づく経路：月次の点検のログの確認（40節）

### 判断の理由（検知方式の修正）

- 接続先を127.0.0.1にするのは、外部の名前解決に依存せず、Nginxが実際に何を出しているかだけを見るためである
- その代わり、DNSやファイアウォールの問題は検知しない。本節の検知は「更新と反映が働いているか」を対象としており、経路全体の到達性は対象外である
- 異常系が1つ広がった。TLSが確立できない場合（Nginxが停止している、設定が壊れているなど）も知らせる

### 検証

**1. 練習実行で手順を通す**

```bash
sudo certbot renew --dry-run --run-deploy-hooks
```

期待する出力：`Congratulations, all simulated renewals succeeded`

**2. 本番で一度更新し、張り替わることを確認する**

更新前の状態を記録する。

```bash
echo | openssl s_client -connect new.ikshowcase.site:443 -servername new.ikshowcase.site 2>/dev/null | openssl x509 -noout -serial -enddate
sudo certbot certificates | grep -E 'Serial Number|Expiry Date'
sudo ls -l /etc/letsencrypt/archive/new.ikshowcase.site/
```

更新する。

```bash
sudo certbot renew --force-renewal
```

同じコマンドで照合する。

| 確認 | 期待すること | 意味 |
|---|---|---|
| サーバーが提示するシリアル | 変わっている | Nginxが新しい証明書を読み直した証拠。hookが実際に働いた |
| ファイル側のシリアル | 変わり、サーバー側と一致 | ファイルと提示内容がずれていない |
| archive/ | cert2.pemなどが増えている | 更新のたびに実体が増える |

サーバーが提示するシリアルを見ることが要である。

hookが働かなければ、ファイル側だけが新しくなり、サーバーは古いシリアルを提示し続ける。2つを突き合わせることで、「更新した」と「更新が反映された」を区別できる。

【追記（2026-10-27）】サーバーが提示する証明書の notBefore（有効期間の始まり）も見る。上のコマンドの `openssl x509` に `-startdate` を足す。

```bash
echo | openssl s_client -connect new.ikshowcase.site:443 -servername new.ikshowcase.site 2>/dev/null | openssl x509 -noout -serial -startdate -enddate
```

新しい証明書の notBefore と、更新の前の証明書の期限（notAfter）の差が、期限の何日前に更新したかの目安になる。台帳 41-6 の、閾値を20日から25日に上げられるかの判断の材料にする。

Let's Encrypt が notBefore を実際の発行より前にずらすかは、公式の文書（CPS など）では確かめていない。検索で見つかったのは、Let's Encrypt の技術者が CA/Browser Forum の議論で「時計のずれに備えて、すべての証明書を1時間さかのぼらせている」と書いているという要約と、同じ趣旨のコミュニティの回答である（https://archive.cabforum.org/pipermail/validation/2021-April/001654.html 、https://community.letsencrypt.org/t/certificate-not-valid-before-dated-1-hour-prior-to-generation/47246 。どちらもページを開けず、本文は確かめていない。2026-10-27）。ずれていたとしても1時間ほどで、日の単位の目安には効かない（推測）

**3. 検知の仕組みを、発火させて確かめる**

```bash
sudo /etc/update-motd.d/99-cert-expiry
sudo sed -i 's/^THRESHOLD_DAYS=20$/THRESHOLD_DAYS=200/' /etc/update-motd.d/99-cert-expiry
sudo /etc/update-motd.d/99-cert-expiry
sudo sed -i 's/^THRESHOLD_DAYS=200$/THRESHOLD_DAYS=20/' /etc/update-motd.d/99-cert-expiry
sudo sed -i 's/^HOST=.*/HOST=does-not-exist.example/' /etc/update-motd.d/99-cert-expiry
sudo /etc/update-motd.d/99-cert-expiry
sudo sed -i 's/^HOST=.*/HOST=new.ikshowcase.site/' /etc/update-motd.d/99-cert-expiry
grep -nE '^(HOST|THRESHOLD_DAYS)=' /etc/update-motd.d/99-cert-expiry
sudo /etc/update-motd.d/99-cert-expiry
```

| 実行 | 期待する出力 |
|---|---|
| 1回目（正常） | 何も出ない |
| 2回目（閾値200） | 残り日数の警告 |
| 3回目（存在しない名前） | 「証明書を取得できません」 |
| grep | 復元されていること |
| 4回目 | 何も出ない |

3回目は、36節の443番の受け皿（`ssl_reject_handshake`）を利用している。存在しない名前で接続すると暗号化の約束が断られ、証明書が取れない。サービスを止めずに異常系を試せる。

発火することと、静かでいられることの両方を確認して、はじめて使える仕組みになる。出っぱなしの警告はすぐ無視されるようになる。

【追記（2026-10-29）】初回の自動更新を観測した（7-9a）。

**上の「2」には、強制の更新が入っている。** 「2」は本番で一度更新して張り替わることを確かめる手順で、途中に `sudo certbot renew --force-renewal` がある。上から順に打つと更新が1回起き、発行の枠（判断2）を1つ使う。**自動の更新が起きたかを観測するだけのときは、次の3行だけを使う。**

```bash
echo | openssl s_client -connect new.ikshowcase.site:443 -servername new.ikshowcase.site 2>/dev/null | openssl x509 -noout -serial -startdate -enddate
sudo certbot certificates | grep -E 'Serial Number|Expiry Date'
sudo ls -l --time-style=full-iso /etc/letsencrypt/archive/new.ikshowcase.site/
```

`--time-style=full-iso` は、`archive/` のファイルが書かれた時刻を秒まで出すために付ける。サーバーが提示する証明書の notBefore と比べるため。

実測（2026-10-29、時刻は UTC。人がサーバーで行った）：

| 項目 | 値 |
|---|---|
| サーバーが提示する証明書 | シリアル番号 `05FC8089921A1DC357F410D075EDC1E6E2DB`、notBefore 2026-10-27 07:31:53、notAfter 2027-01-25 07:31:52 |
| `sudo certbot certificates` | Serial Number `5fc8089921a1dc357f410d075edc1e6e2db`（先頭の0を省いた同じ番号）、Expiry Date 2027-01-25 07:31:52+00:00 |
| `archive/` の3世代目（`cert3.pem` など） | 2026-10-27 08:30:25 に書かれた。`cert2.pem` は 2026-08-28 08:40:05、`cert1.pem` は 2026-08-26 08:11:42 |

- ファイルの側とサーバーが提示する側のシリアル番号が一致した。更新が Nginx に反映されている（deploy hook が働いた）
- 更新は、前の証明書の期限（2026-11-26 07:41:31）の29日23時間11分前に起きた（ファイルが書かれた時刻から計算した）。判断3 の「期限の約30日前」と合う
- notBefore は、ファイルが書かれた時刻より58分32秒前だった。上の追記（2026-10-27）で、notBefore を実際の発行より前にずらすかは確かめていないとした点は、この証明書については約1時間さかのぼっていることを実測で確かめた（ファイルが書かれた時刻を発行の時刻とみなした。公式の文書は今も確かめていない）
- ログイン時の表示（`99-cert-expiry`）が、更新後の証明書に追従していることを確かめた。上の「3」のうち閾値の部分だけを行った：そのまま動かすと何も出ない → `THRESHOLD_DAYS` を200にして動かすと、警告に「期限: Jan 25 07:31:52 2027 GMT」が出た → 20に戻し、`grep` で `HOST=new.ikshowcase.site` と `THRESHOLD_DAYS=20` を確かめ、もう一度動かすと何も出ない。「3」のうち `HOST` を存在しない名前にする部分は行っていない

**閾値は20日のまま変えない**（7-9a の判断、2026-10-29）。25日に上げると、最悪の場合に気づく時点が期限の5日前から10日前になる。しかし 2027-02-10 以降の64日の証明書では、更新が期限の約21日前になり（判断3 の表）、正常な更新のたびに警告が出るため、その前に閾値を設計し直すことが台帳 41-6 で決まっている。上げる効き目はそれまでの間だけで、上げると本番のスクリプトとこの節の写しを変えることになる。**再検討の条件：Let's Encrypt が64日への切り替えを延期したとき。** 気づく経路：台帳 41-6 の1行目の期限（2027-02-10）の前に、出典の予定を見直すとき

### 実測結果

| 項目 | 値 |
|---|---|
| 更新タイマー | snap.certbot.renew.timer。1日2回、有効 |
| snap自体の更新確認 | 1日4回（`snap refresh --time`）。certbotの版は最大6時間で変わりうる |
| ARIへの対応 | 更新設定ファイルに`[acme_renewal_info]`と`ari_retry_after`を確認 |
| 更新前後のシリアル | 064DC1E4... → 069E13CE...（サーバーが提示する値も変わった） |
| archive/ | cert2.pemなどが追加された |
| ログイン時のスクリプトの実行権限 | root。`/etc/letsencrypt/live`は`drwx------`で`<USER>`からは読めないが、表示は出た。ただし修正A以降のスクリプトは`/etc/letsencrypt/live`を読まないため、この性質には依存していない |

【注記（2026-10-24）】この表は、2026-08-28 の時点の実測である

### あわせて記録する事実

- 更新のたびに秘密鍵も作り直される（`privkey2.pem`）。鍵の寿命も証明書と同じ長さに揃うため、鍵が漏れたときに影響が及ぶ期間が自動的に短くなる
- 古い証明書は失効しない。archive/に残り、自身の期限まで有効なままである。「置き換えた」と「無効にした」は別である

---

## 38. URL の正規化とアプリ側の整合

**目的**：アプリが外へ宣言する住所を、正規のものに揃える。

### 登場人物と、住所が決まる2つの経路

【経路1：設定から】

```
.env の APP_URL
   ↓（config:cache のときに固定される）
bootstrap/cache/config.php
   ↓ config('app.url')
   ├─ PageMetaBuilder   ──> og:url, og:image, canonical
   ├─ SitemapController ──> sitemap.xml の全 URL
   ├─ robots.txt のルート ──> Sitemap: の行
   └─ Laravel既定のメールレイアウト ──> メール本文のリンク（推測）
```

**実測（2026-09-23）：本番から送ったメールの本文（テキスト版とHTML版の両方）に、`APP_URL`と同じURLがリンクとして現れた。推測：Laravelの既定のメールレイアウトが、この値をリンク先に使っている。コードを読んで確認していない。**

【経路2：要求から】

```
ブラウザの要求（Host ヘッダ ＋ HTTPS パラメータ）
   ↓
Nginx ──fastcgi_param HTTPS──> PHP
   ↓ 要求から組み立てる
   └─ @vite ──> build/assets/*.css, *.js
```

経路1に乗るものは、すべて外向けの宣言である。見に来た相手によって変わってはいけない。
経路2に乗るものは、要求ごとに正しい値になればよい。

### 判断1：暗号化の事実は、既に PHP へ伝わっている

- 実測：`/etc/nginx/fastcgi_params`の13行目に`fastcgi_param HTTPS $https if_not_empty;`がある
- 実測：`@vite`の出力が`https://new.ikshowcase.site/build/assets/...`になっている。PHPがスキームとホストの両方を正しく認識している証拠である
- 【注記（2026-10-24）】上の2つの実測は、2026-08-29 の時点のものである

したがってTrustProxiesの導入は不要である。

推測：TrustProxiesは、別の場所にある転送役が`X-Forwarded-*`を付けて渡してくる場合の仕組みだと理解している。未確認。ここではNginxとPHP-FPMが直接つながっており、Nginx自身が暗号化を解いているため、上記の1行が直接の経路になる。

16節（Ubuntuのphp.iniは既に本番向けだった）と同じ形である。変更が必要だろうという想定で始めず、実効値を見た結果、触る必要がなかった。

### 判断2：APP_URLを正規の住所にする

末尾のスラッシュは付けない。PageMetaBuilderもSitemapControllerも`rtrim(..., '/')`で落としているが、落とす処理に頼らず、最初から正しい形で入れる。

### 判断3：SESSION_SECURE_COOKIEを明示する

- 実測：設定しない状態でも、httpsでアクセスするとcookieに`secure`が付いていた
- 推測：未設定は「無効」ではなく、要求が暗号化された経路で来たかどうかで自動的に決まるという意味だと理解している。未確認

明示する理由は、19節で、本番に必要な値は .env.example の既定値に依存せずすべて明示的に設定するとした方針に従うためである。

この変更の効果は、現在の構成では観測できない。80番が転送専用であり、Laravelが暗号化されていない経路で応答することがないためである。目的は観測できる変化ではなく、依存を1つ減らすことである。

**【追記（7-5b）】`SESSION_SECURE_COOKIE`を`.env.example`に足さないと判断した。** 理由：`.env.example`は開発環境のテンプレートであり、**本番固有の設定の台帳は19節である。両方に置くと、値が変わったときに2箇所を直すことになり、片方が古くなる。** 実測（2026-09-23）：本番の`.env`と`.env.example`のキーの差は、この1件だけである。

### 判断4：canonicalをこの段階で実装する

7-9でapexへ切り替えると、apexとnew.の両方で同じ内容にアクセスできる期間が発生する。

- 推測：検索エンジンは、同じ内容を複数のURLで見つけたとき、どちらを本物とするかを自分で判断すると理解している。未確認。その判断がこちらの意図と一致する保証はない
- IPアドレスと無関係な名前は、25節・36節で応答自体を返さないようにしてある。閉じられるものは既に閉じてある
- apexとnew.はどちらも閉じられないため、宣言が必要になる

値はog:urlと同じ組み立てとする（スキームとホストはconfig('app.url')、パスは要求から）。config('app.url')に乗せることで、7-9でAPP_URLを変えた時点で自動的に追随し、7-9でのコード変更が不要になる。

13節で推測による先回りを避けたことには当たらない。13節は、必要になるかどうか分からないものを入れなかった判断であり、今回は必要になることが確定している。

【追記（2026-10-30）】**7-9 では apex を切り替えない。上の判断4 の前提「7-9でapexへ切り替えると、apexとnew.の両方で同じ内容にアクセスできる期間が発生する」は、起きなくなった**（7-9b。人の承認、2026-10-30）。

- **apex（`ikshowcase.site`）は新サーバーへ切り替えず、ロリポップに残す。** 理由：ロリポップは、apex・`www`・使っているサブドメイン（`learning-app`・`project-lite`）を含む10個の名前を、1枚の証明書にしている（2026-10-30 に、apex・`www`・`learning-app`・`project-lite`・`hairtech` へ `openssl s_client` で接続し、5つとも同じシリアル番号と同じ10個の SAN が返った）。ACME では、1つの注文に入れた名前の検証がすべて通らないと、証明書は発行されない（RFC 8555 §7.1.6。Let's Encrypt の rate-limits の文書にも「Before a certificate can be issued, all authorizations in the order must be successfully validated.」）。apex の DNS を新サーバーへ向けると、ロリポップの更新に、使っているサブドメインまで巻き込まれうる。ロリポップがその場合にどうするかは、公式のサポートのページを開けず、確かめられなかった
  - 代償：公開の URL が apex ではなくサブドメインになる。後から取り戻せる
  - **再検討の条件：ロリポップの契約を終えるとき、または `learning-app`・`project-lite` をロリポップから移すとき**
  - この判断は、7-3d-1 からの「`new.` は公開前の仮の名前で、7-9 で apex へ切り替える」という前提を覆す
- **公開する名前は `new.ikshowcase.site` のまま。** DNS は変えない。`APP_URL` も `new.` のままでよく、canonical・og:url・sitemap・robots は今のまま `new.` を指す（本番の今の値は、7-9c の当日の手順の始めに見る）。canonical は外さない（`APP_URL` に追随する宣言として残す）
- **apex は、ロリポップの側で `https://new.ikshowcase.site/` へ転送する。** 見られなくするだけにはしない。旧サイトの URL を人に伝えたことがあるため（人）
  - 書き方：apex の公開フォルダ（`SocialTech`）の `.htaccess` の先頭（WordPress の区画より上）に `RedirectMatch` を書く。どのパスで来てもトップへ送る（パスは付け足さない）。`/.well-known/` は転送しない
  - **状態コードは 302。** 301 は訪問者のブラウザに長く覚えられ、こちらから消せない。上の再検討の条件があるので、取り消せる形にしておく
  - **302 の再検討の条件：apex を残す判断の再検討の条件と同じ。そのときに 301 にするかも決める**
  - 根拠の文書：`RedirectMatch` はパスを付け足さない（Apache 2.4 の `mod_alias` の文書。Alias と AliasMatch の違いが Redirect と RedirectMatch にも当てはまる）。`.htaccess` の中では、`Redirect` は WordPress の `RewriteRule` より先に評価される（Apache 2.4 の `rewrite/tech.html`）。`.htaccess` は、置いたフォルダとその下にだけ効く（Apache 2.4 の `howto/htaccess.html`、ロリポップの手引き `https://lolipop.jp/manual/hp/htaccess/`）
- **`www`**：ロリポップの設定で、`www` の公開フォルダを `HairTech` から `SocialTech` に変える。`HairTech` は `hairtech.ikshowcase.site` と共有しているので、そこには書かない
- **apex の WordPress のファイルは残す。** 転送で外からは届かなくなる。旧サイトはバックアップしない（残したいものは無い。人）
- ロリポップの側の事実（人がロリポップの画面で見た。2026-10-30）：公開フォルダは、apex が `SocialTech`、`www` と `hairtech` が `HairTech`、`learning-app` が `learning-app`、`project-lite` が `project-lite/public`。フォルダはアカウントの一番上に横に並んでいる（入れ子ではない）ので、`SocialTech` の `.htaccess` は、ほかのサブドメインには効かない見込み。`SocialTech` の中は WordPress 一式で、`.htaccess` は WordPress の既定の区画だけ。ロリポップの無料の独自 SSL は、すべての名前で使っている
- 転送は 7-9c で行う。当日の手順の下書きは `.reviews/7-9-11-runbook-9c.md`（作業の記録。リポジトリの追跡の外）。行った後に、転送の実物の写しと確かめた結果を書く

【追記（2026-10-31）】**7-9c で、apex と `www` の転送を行った**（人がロリポップの画面で行った。2026-10-31）。

- **順序**（人の承認、2026-10-31）：Basic 認証を外す（33節）→ 応答確認のコミットを push して Deploy する（30節）→ ロリポップで転送する。人の理由：転送先を開けて確かめてから、入口を開く。転送を先にすると、転送先が認証で入れない間ができる。応答確認は、認証があると通らない
- **`.htaccess`**：ロリポップ!FTP で `SocialTech/.htaccess` をダウンロードして控えにし、先頭（WordPress の区画より上）に次の2行と空行を足した。WordPress の区画は変えていない

【写し（2026-10-31）】次の2行は、ロリポップの `SocialTech/.htaccess` の先頭の写しで、正はロリポップにある。突き合わせるときは、ロリポップ!FTP で `.htaccess` をダウンロードし、全文をこの2行と、変える前の控えに足したものと比べる（語で絞る `grep` は使わない。36節の「本番と、このブロックを突き合わせる手段」と同じ理由）。変える前の控えは、人の手元の作業用フォルダ（リポジトリの外、`portfolio-drafts/7-9c/htaccess-SocialTech-backup.txt`）にある

```apache
# Temporary redirect to new.ikshowcase.site (7-9c). /.well-known/ is not redirected.
RedirectMatch 302 ^/(?!\.well-known/) https://new.ikshowcase.site/
```

- **パーミッションは 644 のままにする**（人が画面で見た。人の承認、2026-10-31）。ロリポップの手引きは604 を勧める（「アップロード後、パーミッションを604に設定します」。`https://lolipop.jp/manual/hp/htaccess/`）。644 は、ほかの利用者にも読める形だが、中身に秘密が無い（人）。再検討の条件：この `.htaccess` に秘密に当たるものを書くとき
- **`www`**：ロリポップの設定で、`www` の公開フォルダを `HairTech` から `SocialTech` に変えた。変えた時刻は記録していない。転送が見えたのは、08:56 UTC（まだ `hairtech.` への 301）と 09:06 UTC（`new.` への 302）の間
- **確かめ**（Claude Code が外から `curl -sI` で見た。2026-10-31。出力の控えは `.reviews/7-9-17-before-redirect.txt`・`7-9-18-after-redirect-5-1-5-2.txt`・`7-9-19-after-redirect-5-3.txt`。作業の記録で、リポジトリの追跡の外）

| 見たもの | 転送の前（08:33 UTC） | 転送の後 |
| --- | --- | --- |
| `https://ikshowcase.site` の `/`・`/wp-login.php`・`/local-xdebuginfo.php`・`/2020/01/sample-post/` | 200・200・500・404 | 4つとも `302`、`location: https://new.ikshowcase.site/`（パスは付かない。08:49 UTC） |
| `https://ikshowcase.site/?p=1` | `301`、`/hello-world/` へ | `302`、`https://new.ikshowcase.site/?p=1`（クエリは付いた） |
| `http://ikshowcase.site/` | `301`、`https://ikshowcase.site/` へ | `302`、`https://new.ikshowcase.site/`（HTTPS への 301 を経ない） |
| `hairtech`・`learning-app`・`project-lite` の `/` | 200・`302`（`login.php` へ）・200 | 変わらない |
| `http://ikshowcase.site/.well-known/acme-challenge/test-nonexistent` | `403`、`Server: nginx`（ロリポップの前段） | 変わらない |
| `https://ikshowcase.site/.well-known/acme-challenge/test-nonexistent` | `404`、`server: Apache` | **`302`、`https://new.ikshowcase.site/`**（期待と違った。下） |
| `https://www.ikshowcase.site/`・`http://www.ikshowcase.site/` | `301`、`hairtech.` へ | どちらも `302`、`https://new.ikshowcase.site/`（09:06 UTC）。`hairtech.` は 200 のまま |

- 人がゲストのウィンドウで、`https://ikshowcase.site/` と `https://www.ikshowcase.site/` から新サイトのトップに着いた
- **期待と違ったもの：HTTPS の `/.well-known/` の下の存在しないパスも、`new.` へ転送された。今のままにする**（人の承認、2026-10-31）
  - 理由：`/.well-known/` を除いた目的は、ロリポップの証明書の更新の通り道を邪魔しないことである。HTTP-01 の検証は80番だけで行われ、HTTP の `/.well-known/` は前段の nginx が受けている（上の表の `403`。転送の前と同じ）ので、目的は守られている。書き直すと、記述の誤りで500 を出す危険のほうが大きい（ロリポップの手引き：記述に誤りがあると、そのディレクトリ以下が「500 Internal Error」）
  - 原因の推測：存在しないパスが WordPress の規則で `index.php` に回され、そのパスでもう一度 `RedirectMatch` に一致した。**確かめていない。** そうなら、`/.well-known/` の下に実在するファイルは転送されない見込み（これも確かめていない）
  - **再検討の条件：ロリポップの apex の証明書の更新が失敗したとき**（今の証明書の期限は 2027-01-19。2026-10-30 の実測。この節の【追記（2026-10-30）】の調べ）

### 手順

```bash
cd /var/www/portfolio
sed -i 's|^APP_URL=.*|APP_URL=https://new.ikshowcase.site|' .env
grep -n '^SESSION_SECURE_COOKIE=' .env || echo 'SESSION_SECURE_COOKIE=true' >> .env
grep -nE '^(APP_URL|SESSION_SECURE_COOKIE)=' .env
```

`.env`全体は表示しない。APP_KEYが含まれるため（7-2）。

`sed`の区切り文字に`|`を使うのは、値に`/`が含まれるためである。

```bash
php artisan config:cache
```

続けて、30節の権限再適用ブロックを実行する（次項の理由による）。

【注記（2026-10-24）】この方式（30節の権限再適用）は、7-4b で廃止した。今は、30節の `bin/deploy.sh` がキャッシュを作り直し、権限は作られる時点で満たされる（30節）

```bash
php artisan about --only=environment
curl -s -u '<USER>' https://new.ikshowcase.site/ | grep -oE 'https?://[a-zA-Z0-9./_-]+' | sort -u
curl -s -u '<USER>' https://new.ikshowcase.site/robots.txt
curl -s -u '<USER>' https://new.ikshowcase.site/sitemap.xml | head -5
```

期待する出力：`http://`で始まるURLが1つも残らないこと。

### 実測：config:cacheは権限を緩める

7-3d-1で推測として記録していた内容が、実測で確認された。

| | `bootstrap/cache/config.php` |
|---|---|
| config:cacheの前 | `-rw-r-----`（640） |
| config:cacheの直後 | `-rw-rw-r--`（664） |
| 30節の再適用の後 | `-rw-r-----`（640） |

- グループ（www-data）に書き込みが付く。29節で締めた穴が開き直る
- その他に読みが付く。`o=`の設計に反する
- `routes-v7.php`は作り直されない（更新日時が変わらない）
- グループはwww-dataのまま。ディレクトリのsetgidが働いている

実測：原因はサーバーのumaskが0002であることと、ディレクトリにsetgidがあること（30節に記録済み）。

したがって、設定を1行変えるだけの作業にも、30節の権限再適用が必要である。

**【後日の訂正（7-5b）】上の、30節の権限の再適用が必要であるという記述は、現在は成立していない。** 7-4bで権限の設計を変えた際に、**30節の権限の再適用は廃止された。7-4bの変更が、この節に反映されていなかった。** そのため、この節を読んで`config:cache`が権限を緩めることを知った人が、**存在しない手順を探すことになる。**

**現在の扱いは23節に記録した。**

### canonicalの実装

`app/Services/PageMetaBuilder.php`と`resources/views/app.blade.php`を変更した。既存のテスト（`tests/Feature/PageMetaTest.php`）の共通アサーションに検証を追加しており、全6ページが対象になっている。

既知の制限：クライアント側での画面遷移では、canonicalもog:urlも更新されない（7-2でSSRを採らない判断をしているため）。ただし検索エンジンは各URLを直接取得するため、影響しない。

### 検証

```bash
curl -s -u '<USER>' https://new.ikshowcase.site/ | grep -iE 'canonical|og:url'
curl -s -u '<USER>' https://new.ikshowcase.site/about | grep -iE 'canonical|og:url'
```

期待する出力：

| ページ | canonicalとog:url |
|---|---|
| トップ | どちらも`https://new.ikshowcase.site/` |
| /about | どちらも`https://new.ikshowcase.site/about` |

2つのページを見ることに意味がある。パスだけが変わり、スキームとホストは変わっていないことが、設計の説明ではなく実物として確認できる。

### 30節の手順を初めて通した記録

このカードで、30節のデプロイ手順を省略せずに通した。

- 実測：`npm run build`の成果物のファイル名は変わらなかった（`app-CYEMFStJ.js` / `app-BqLPbuc1.css`）。フロント側を変更していないため。21節で実測した、ビルド成果物が環境をまたいでも一致するという結果の、時間をまたいだ版にあたる
- 実測：`php artisan about --only=cache`で`Config` / `Routes` / `Views`が`CACHED`

PHPのファイルしか変えていないため`npm ci`は不要に見えるが、省略しなかった。状況ごとに省略を判断し始めると、その判断を毎回正しく行う必要が生まれるためである。

---

## 39. 配信ヘッダ

**目的**：中身は変えず、返し方を整える。

### ブラウザが1ページを表示するまで

【1回目の訪問】

```
ブラウザ ──① 通信路を開く────────> サーバー
         ──② 暗号化の約束を交わす──>        ← ここが重い
         ──③ HTML をください──────>
         <──── HTML ────────────         ← 圧縮が効く
              （HTML の中に CSS と JS の在りかが書いてある）
         ──④ CSS と JS をください──>        ← HTTP/2 が効く
         <──── CSS と JS ───────         ← 圧縮が効く
```

【2回目の訪問】

```
         ──① 通信路を開く────────>
         ──② 暗号化の約束（短縮版）──>      ← セッション再利用が効く
         ──③ HTML をください──────>
         ✗ CSS と JS は要求しない            ← キャッシュが効く
```

手段は3つあり、効く場所が違う。圧縮は「送るものを小さくする」、キャッシュは「そもそも送らない」、接続の再利用は「送るための下準備を省く」。

### 判断1：圧縮の対象は、実測より少し広く取る

実測：このサイトが返しているContent-Typeは次のとおり。

| 住所 | Content-Type |
|---|---|
| / | text/html; charset=utf-8 |
| CSS | text/css |
| JS | application/javascript; charset=utf-8 |
| sitemap | application/xml; charset=UTF-8 |
| robots | text/plain; charset=UTF-8 |
| PNG | image/png |

【注記（2026-10-24）】この表は、2026-08-30 の時点の実測である

実測に現れていない種別も含めている。理由は代償の非対称性である。

| | 13節（php8.5-intlを入れなかった） | 本節（gzip_typesに足す） |
|---|---|---|
| 書きすぎの代償 | ある（更新の対象と攻撃面が増える） | ゼロ（現れない種別を書いても何も起きない） |
| 書き漏らしの代償 | 明確なエラーが出る | 黙って無圧縮になる |

書きすぎの代償と、書き漏らしの代償が非対称なとき、広いほうに倒す。13節で先回りしなかったのは、代償があったからである。

`application/json`を含めているのは、Inertiaがクライアント側の画面遷移でJSONを受け取るためである（HTMLの応答に`Vary: X-Inertia`が付いていることが根拠）。

画像（`image/png`）は含めない。既に圧縮されており、縮まない。

`text/html`は書かない。

- 実測：`gzip_types`に書いていないのに、HTMLは圧縮された
- 推測：Nginxは`text/html`を常に対象にすると理解している。未確認

### 判断2：ビルド成果物の期限は無限にする

```
app-BqLPbuc1.css
    ─────────
    この部分はファイルの内容から算出されている（21節で実測）
```

内容が変われば、名前が変わる。

| | ビルド成果物 | HTML |
|---|---|---|
| 住所 | `.../app-BqLPbuc1.css` | `.../about` |
| 内容が変わったら | 住所も変わる | 住所は変わらない |
| 古いキャッシュが残っていたら | 参照されなくなるだけ | 古い内容が出続ける |

「絶対に変わらない」と言い切れるのは、名前が内容を保証しているときだけである。

更新の頻度は理由ではない。仮に毎日更新しても、名前が変わる限り期限は無限でよい。

`/images/`には付けない。ファイル名にハッシュが無く、内容が変わっても名前が変わらないため。画像の扱いは7-7で決める。

【7-7d で決めた（2026-10-13）】`/images/` と、決まったパスのアイコン2つに、キャッシュの指示を付けた。設定は36節にある。

- **`/images/` の下：期限を7日にする**（`expires 7d;` → `Cache-Control: max-age=604800`）。`immutable` は付けない
  - 理由：ヘッダが無いと、ブラウザは `Last-Modified` から期限を推定してよく、期限が成り行きで決まる（出典：RFC 9111 §4.2.2。https://www.rfc-editor.org/rfc/rfc9111.html#section-4.2.2 ）
  - 差し替えるときは新しい名前で置く規則（40節）があるので、期限を延ばしても古い画像は出にくい。ただし規則は人が守るもので、破ったときに閲覧者の手元に古い画像が残る期間を7日に抑える
  - 名前にハッシュが無いので、`immutable` は付けない
- **`/favicon.ico` と `/apple-touch-icon.png`：使う前に毎回確かめさせる**（`expires -1;` → `Cache-Control: no-cache`）
  - 理由：この2つは同じ名前のまま差し替える（40節）。**ヘッダを付けないことは、期限が短いことを意味しない。** 推定の期限は `Last-Modified` からの経過に比例する（出典：RFC 9111 §4.2.2）ので、長く変えずにいるほど、差し替えた後に古いアイコンが長く残る
  - `ETag` があるので、確かめる通信は小さい（実測 2026-10-13：2つとも `ETag` が返る）
- **存在しない画像のパスには、Laravel に回さず Nginx が404を返す。** 画像は HTML のページではなく、`<img>` が読み込むもので、404 の本文をサイトの見た目にする必要が無い
- `<link>` からだけ指すアイコンの SVG は対象にしない。命名の規則に従い、差し替えれば名前が変わるため

**再検討の条件**（`/images/` の7日）

1. 7-9 の Performance の実測で、画像のキャッシュの期限が短いと指摘されたとき
   - 気づく経路：(b) 定期的に見る場所に出る。7-9 で Performance を測る予定がある（41-5）
2. 命名の規則を破って、同じ名前で画像を上書きしたことが、一度でも起きたとき
   - 気づく経路：(c) 人が指摘する。上書きを機械で検出する仕組みは無い。CI で `public/images/` の既存のファイルの変更（`git diff --diff-filter=M`）を検出すれば (a) に移せる見込み（推測）だが、**移さないと決めた**（7-7d）。破ったときの影響は、閲覧者の手元に古い画像が最大7日残ることで、7日で自然に解消する。CI に検出を足すと、持ち続ける検査が1つ増える

【注記（2026-11-01）】条件1 は、7-9d の Lighthouse（13.5.0、モバイル、simulate）で文面には当たった。`cache-insight`（Use efficient cache lifetimes）が、`/images/` の下の画像を期限7日として挙げた（本番、2026-11-01。トップは1件で約2KiB、作品詳細は6件で約18KiB）。ただし FCP と LCP が縮む見込みは 0ms だったので、期限は7日のまま変えない（人）。**条件1 は、今後は「期限を延ばすと表示が速くなると見込まれたとき」と読む**（7-9d で書き直した。上の文面は決めた当時のまま残す）。測った値は `docs/development.md` の9節

### 判断3：HTTP/2と、暗号化の約束の再利用

- 実測：設定前はHTTP/1.1、設定後はHTTP/2
- 実測：暗号化の約束の再利用は働いている（`Reused`を確認）
- 未確認：`ssl_session_cache`を足したことが再利用の原因かどうか。設定前を測っていない。Nginxは既定で別の方式を持つため、足す前から再開できていた可能性がある
- 未確認：再利用が`ssl_session_cache`（サーバー側のキャッシュ）で成立しているのか、セッションチケットで成立しているのかは切り分けていない。どちらであっても本節の設定の判断は変わらないため、検証していない

**測り方について（重要な記録）**

実測：`openssl s_client -reconnect`では6回とも`New`になり、`-sess_out`で券を保存してから`-sess_in`で繋ぎ直すと`Reused`になった。測り方によって結果が変わった。

推測：原因は、TLS 1.3では再開に使う券が握手の完了後に届くため、即座に繋ぎ直すと受け取れていないからだと理解している。未確認。

正しい測り方は次のとおり。

```bash
rm -f /tmp/sess.pem
sleep 1 | openssl s_client -connect new.ikshowcase.site:443 -servername new.ikshowcase.site -sess_out /tmp/sess.pem >/dev/null 2>&1
ls -l /tmp/sess.pem
sleep 1 | openssl s_client -connect new.ikshowcase.site:443 -servername new.ikshowcase.site -sess_in /tmp/sess.pem 2>/dev/null | grep -E '^(New|Reused)'
rm -f /tmp/sess.pem
```

`ls -l`で券を受け取れたことを先に確認する。これが無いと、券を受け取れていない場合に「再開できていない」と誤って結論する。

「動いていない」と「測れていない」は別である。測定が失敗しているとき、結果は「動いていない」と同じ顔をする。

### 判断4：セキュリティヘッダは3つ入れる

サーバー側では潰せないものだけを書く。ブラウザの中で起きることは、サーバーからは潰せない。

| ヘッダ | ブラウザへの依頼 |
|---|---|
| `X-Content-Type-Options: nosniff` | 中身の種類を推測せず、宣言したとおりに扱ってほしい |
| `Referrer-Policy: strict-origin-when-cross-origin` | 他サイトへ移るとき、どのページから来たかを詳しく渡さないでほしい |
| `X-Frame-Options: DENY` | 他のサイトの枠の中に表示しないでほしい |

推測：`add_header`は、既定では成功時の応答（200など）にしか付かないと理解している。未確認。

ただし、この判断はこの事実の真偽に依存しない。`always`を付ける代償はゼロであり、付けない場合の代償は「401に付かないかもしれない」である。判断1（圧縮の対象を広く取る）と同じ非対称の構造であり、広いほうに倒している。

実測：`always`を付けた状態で、401の応答に3つとも付いていることを確認した。

**入れなかったもの**

| | 理由 |
|---|---|
| HSTS | 7-9で判断すると決定済み（相手側に残り、取り消せないため） |
| CSP | 許可を書き漏らすと画面が真っ白になる。許可すべき読み込み先は、実コンテンツと画像が入る7-6・7-7の後でないと確定しない。7-9で判断する |
| Permissions-Policy | 網羅的に書けず、書き漏らしたものは有効なまま残る。効く場面はCSPと同じ（スクリプトの注入）であるため、CSPと一緒に7-9で判断する |

【訂正（7-3d-4の振り返りで発覚）】当初この理由を「このサイトはカメラや位置情報を呼ぶコードを持たないため、構造的に起きない」と記載していたが、誤りである。

Permissions-Policyが守る相手は、自分のコードではなく、注入されたスクリプトである。自分のコードがカメラを呼ばないことは、注入されたスクリプトが呼ばないことを意味しない。

正しい理由：Permissions-Policyが効く場面は、CSPが効く場面と同じ（スクリプトの注入）である。CSPを7-9へ回した以上、Permissions-Policyだけ先に入れても、同じ場面の片側しか塞がらない。したがって、CSPと一緒に判断する。

判断（今回は入れない）は変わらない。訂正が必要なのは理由である。

【訂正（7-4a-1）】上の「正しい理由：Permissions-Policyが効く場面は、CSPが効く場面と同じ（スクリプトの注入）である」も誤りである。

出典：MDNはPermissions-Policyを "provides a mechanism to allow and deny the use of browser features in a document or within any `<iframe>` elements in the document" と定義する（https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy ）。CSPについては "The primary use case for CSP is to control which resources, in particular JavaScript resources, a document is allowed to load."、"This is mainly used as a defense against cross-site scripting (XSS) attacks, in which an attacker is able to inject malicious code into the victim's site." とする（https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP ）。

この2つの定義から言えること：CSPはリソースの読み込みとスクリプトの実行を制限し、Permissions-Policyは機能APIへのアクセス可否を制御する。両者が関わるのは同じ脅威（注入されたスクリプト）だが、効く場面（制御ポイント）は別である。7-3d-4の訂正は前段（守る相手は注入されたスクリプトである）だけを直しており、後段（効く場面が同じ）は不正確なまま残っていた。

判断を「7-9でCSPと一緒に判断する」から「入れない」に変更する。入れない理由と、理由が二度誤った経緯は 41-7 に記載する。判断（入れない）自体は初回から変わっていない。

【追記（2026-11-02）】7-9e で、上の表で入れなかった HSTS と CSP を入れた。上の表と訂正は、決めた当時の経緯として残す。

- **HSTS を入れる**（人の承認）。値は `max-age=31536000`（1年）で、`includeSubDomains` と `preload` は付けない。Nginx の `server` と `/build/` に `always` で書いた（判断5 のため `/build/` にも書く。`/images/` とアイコンは `expires` だけなので書かない）。設定の写しは36節
  - 理由（人）：再訪した人の、暗号化されていない最初の1回が無くなる（問い合わせのフォームがある）。証明書が切れたときの違いは「警告を越える手段が無くなる」ことで、どちらにしても直すのは証明書（警告を越えてまで見に来ることは想定しない）。本当に困るのは `new.ikshowcase.site` で HTTPS をやめるとき（名前を手放すなど）だが、7-9b で `new.` が公開の名前になり、見込みは低い
  - 段階的に延ばす形は取らない。確かめるべき読み込みがすべて HTTPS で、期日の付いた作業が増えるため。`includeSubDomains` は、下の名前が無く得るものが無い（台帳 41-9）。`preload` は、ドメインの元から `includeSubDomains` 付きで送る必要があり、ロリポップの名前にも効くので使えない
  - 出典：HSTS があると、証明書の誤りのときにブラウザは警告を越えて進む手段を出さない。取り消すには `max-age=0` を HTTPS で届ける必要がある（MDN の `Strict-Transport-Security`。https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security 。2026-11-02 に読んだ）
  - 実測（2026-11-02、人）：トップ・`/build/` の JS・`/images/` の画像・404 に、`strict-transport-security: max-age=31536000` と今の3つが付いた
  - **再検討の条件：`new.ikshowcase.site` で HTTPS をやめるとき、または公開の名前を変えるとき**
- **CSP はアプリのミドルウェアに置く**（人の承認）。ページが何を読み込むかを決めるのはアプリで、同じ場所で読めて、CI のテストで確かめられるため。通信の方針（HSTS）は Nginx に置く。中身・入れ方・zod の設定・テスト・再検討の条件は `docs/development.md` の10節
- `Permissions-Policy` は「入れない」のまま（台帳 41-7）

### 判断5：add_headerの継承（実測）

実測：locationに`add_header`を1つでも書くと、serverブロックの`add_header`は継承されない。

| /build/の設定 | 返るヘッダ |
|---|---|
| Cache-Controlだけを書く | cache-controlのみ。他の3つは消える |
| 4つとも書く | 4つとも返る |

そして`nginx -t`は、どちらの場合も`test is successful`を返した。

設定としては正しく、しかしヘッダは黙って消える。

実測：同じ位置に置いた`auth_basic`は継承される。`location ^~ /build/`に`auth_basic off`を書いていないため、serverブロックの`auth_basic`がそのまま効く（`/build/`配下を`-u '<USER>'`付きで検証しているのはこのため）。`add_header`だけがlocation側の記述で置き換わり、`auth_basic`は残る。`nginx -t`はどちらの違いも検出しない。

（このときの確認コマンドは記録していない。再確認する場合は、`/build/` 配下と `/` のレスポンスヘッダを比較する）

したがって、必要なヘッダをlocationにも書き直している。重複するが、黙って消えるよりよい。

【7-7d（2026-10-13）】**`expires` は、この継承の規則の対象外である。** location に `expires` だけを書き、`add_header` を書かなければ、server のセキュリティのヘッダは継承されたまま残る。

- 出典：nginx.org の `add_header` の文書は、継承の条件を "These directives are inherited from the previous configuration level if and only if there are no add_header directives defined on the current level." とし、条件に `expires` を含めない（https://nginx.org/en/docs/http/ngx_http_headers_module.html#add_header 。読み取り。「`expires` は対象外」と明示した文は無い）
- 実測（2026-10-13）：`expires` だけを書いた3つの location（`/images/`・`/favicon.ico`・`/apple-touch-icon.png`）の応答と、存在しない画像の404に、セキュリティのヘッダ3つが返った

したがって、画像とアイコンのキャッシュの指示は `add_header` ではなく `expires` で付けた（36節）。`/build/` の4行の書き直しは変えていない。`expires` では `public` と `immutable` を付けられないため（出典：同じ文書の `expires` の項。付くのは `max-age` か `no-cache`）。

【注記（2026-11-02）】7-9e で HSTS を足し、`/build/` の書き直しは5行（`Cache-Control` と4つのヘッダ）になった（36節）。`/images/` とアイコンは `expires` だけなので、HSTS は `server` から継承される（実測 2026-11-02、人：`/images/` の画像に HSTS が付いた）

### 判断6：robots.txtの圧縮で増える件は、対処しない

実測：

```
content-type: text/plain; charset=UTF-8
（content-length の行が無い）

plain: 74 バイト
gzip:  89 バイト   ← 15 バイト増えた
```

推測：`gzip_min_length`は応答の`Content-Length`を見て判断するため、長さが事前に分からない応答には効かない。robots.txtはLaravelがその場で作る応答であり、長さが付かない。未確認。

**対処しない理由**

| 対処案 | 代償 |
|---|---|
| text/plainを対象から外す | 将来、大きなtext/plainを返すようになったとき黙って無圧縮になる。判断1の方針と逆行する |
| robots.txt専用の設定を足す | 15バイトのために設定を1つ増やす |
| 何もしない | 15バイト。robots.txtは稀にしか取得されない |

見つけた問題を直さない判断も、根拠があれば正しい。

text/plainの大きな応答を返すようになったら、再検討する。

### 手順

`/etc/nginx/sites-available/portfolio`の443番のブロックに、次を追加する（設定の全文は36節に反映済み）。

```nginx
    http2 on;

    ssl_session_cache   shared:SSL:10m;
    ssl_session_timeout 1h;

    gzip_types
        text/css
        text/plain
        text/xml
        text/javascript
        application/javascript
        application/json
        application/xml
        image/svg+xml;
    gzip_vary on;
    gzip_min_length 256;
    gzip_comp_level 5;

    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header X-Frame-Options "DENY" always;

    location ^~ /build/ {
        add_header Cache-Control "public, max-age=31536000, immutable" always;
        add_header X-Content-Type-Options "nosniff" always;
        add_header Referrer-Policy "strict-origin-when-cross-origin" always;
        add_header X-Frame-Options "DENY" always;
    }
```

### 検証

```bash
curl -sI -u '<USER>' -H 'Accept-Encoding: gzip' https://new.ikshowcase.site/
curl -sI -u '<USER>' -H 'Accept-Encoding: gzip' https://new.ikshowcase.site/build/assets/<ビルド成果物のCSS>
curl -sI https://new.ikshowcase.site/ | grep -iE 'HTTP/|x-content-type|x-frame|referrer'
```

| | 期待する出力 |
|---|---|
| HTML | `HTTP/2 200`、`content-encoding: gzip`、`vary: Accept-Encoding`、セキュリティヘッダ3つ |
| CSS | `content-encoding: gzip`、`cache-control: public, max-age=31536000, immutable`、セキュリティヘッダ3つ |
| 認証なし | `401`でもセキュリティヘッダ3つ |

圧縮の効果：

```bash
curl -s -u '<USER>' -o /dev/null -w 'plain: %{size_download}\n' https://new.ikshowcase.site/build/assets/<CSS>
curl -s -u '<USER>' -H 'Accept-Encoding: gzip' -o /dev/null -w 'gzip:  %{size_download}\n' https://new.ikshowcase.site/build/assets/<CSS>
```

圧縮の対象と対象外：

```bash
for p in /sitemap.xml /robots.txt /images/og/site.png; do
  printf '%-30s ' "$p"
  curl -sI -u '<USER>' -H 'Accept-Encoding: gzip' "https://new.ikshowcase.site$p" | grep -i '^content-encoding' | tr -d '\r' || echo '(圧縮なし)'
done
```

PNGが圧縮されないことの確認になる。対象に入れていないためである。

### 実測結果

| 項目 | 値 |
|---|---|
| CSSの圧縮 | 58,220 → 12,334バイト（約21%、46KBの削減） |
| プロトコル | HTTP/1.1 → HTTP/2 |
| 暗号化の約束の再利用 | 働いている（原因が本節の設定かは未確認） |
| robots.txt | 74 → 89バイト（増えた） |
| 401へのヘッダ付与 | 付く（`always`の効果） |
| /build/のヘッダ | 書き直さなければ消える。書き直せば付く |

【注記（2026-10-24）】この表は、2026-08-30 の時点の実測である。今の CSS はこの時より小さい（2026-10-23 の開発環境のビルドで 35.25 kB）

このサイトの訪問者は多くが初回だと考えている（推測。確かめていない。2026-10-24 に書き直した）。圧縮による46KBの削減は、そのまま効く。

---

## 40. 運用上の注意（恒久的に発生すること）

### 恒久的に存在するもの（7-4h）

下の「定期的に発生するもの」と「維持依存の索引」は、いつ何をするか（行為）を扱っている（2026-10-24 に「上の」を「下の」に直した）。ここでは、サーバーの上で動き続けているもの、または外部のサービスと結びついているもの（存在）を一覧にする。何があるかを忘れないための一覧であり、対処や判断はここには書かない。

| 何が | 節 | 止まったとき／失われたときに何が起きるか |
| --- | --- | --- |
| Nginx | 12・25・33・36 | サイトに到達できなくなる（推測、未確認） 【注記（2026-10-31）】33節の Basic 認証は、7-9c で撤去した。33節は経緯として残る |
| PHP-FPM | 13・14・16・26〜30 | Nginxは応答するが、PHPが実行できずエラーが返る（推測、未確認） |
| sshd | 7 | SSHで入れなくなる（推測、未確認）。代替経路（コントロールパネルのコンソール機能）は3節に記載 |
| ufw | 8・12・36 | ポートの制限が外れる（推測、未確認）。ConoHaのセキュリティグループが別の層として残ることは8節に記載 |
| snapd（certbotの実行基盤） | 35 | certbotが動かず、証明書が自動更新されなくなる（推測、未確認） |
| ConoHa VPSの契約とセキュリティグループ | 1・8・12・36・40 | この節の「定期的に発生するもの」に記載 |
| ムームードメイン／ムームーDNS | 34 | 名前が引けなくなり、ドメイン名でサイトに到達できなくなる（推測、未確認）。証明書の更新（35節のHTTP-01チャレンジ）も名前解決に依存するため、影響を受けうる（推測、未確認） |
| Let's Encrypt（証明書の発行元） | 35・37 | 更新が続けて失敗すると、無人のまま証明書が失効し、ブラウザが警告を出す（37節）。再発行を繰り返すとレート制限に達しうることは35節に記載 |
| GitHub（リポジトリ・Actions・Rulesets・secrets） | 30 | mainへの書き込みが本番の実行権限に直結すること、GitHubに到達できない場合の代替経路は30節に記載 |
| サードパーティのGitHub Actions | 21・30 | CIとデプロイが動かなくなる（推測、未確認） |
| Resend（メール送信） | 19・34・41-3 | メールが送れなくなる。問い合わせの通知が届かない |
| ロリポップ（apex と `www` の入口。7-9c） | 38 | 旧サイトの URL（`ikshowcase.site`・`www.ikshowcase.site`）から来た人が、新サイトに着かない（推測、未確認）。頼っているのは、`SocialTech/.htaccess` の転送の2行、`www` の公開フォルダ（`SocialTech`）、ロリポップの apex の証明書、ロリポップの契約（38節の【追記（2026-10-31）】） 【追記（2026-11-07）】ロリポップの apex の証明書には、公開を外した名前が SAN に残っている。次の更新で作り直される見込み（推測）で、作り直された後の点検は、この節の「定期的に発生するもの」の月次の点検の3 の【追記（2026-11-07）】 |
| kdump-tools | 41-7 | 実測（2026-09-23）：`active`で常駐している。**この一覧に漏れていた。** 推測：26節が記録しているメモリの実数と、契約している容量との差は、これによる予約である。**確認していない**（41-7） |

**Resendについての補足（7-5b）**：2026-09-23から、本番のメール送信に実際に使用している。接続はSMTPで、`smtp.resend.com`のポート465である（19節）。**APIキーが`.env`と`bootstrap/cache/config.php`に入っており、実測（2026-09-23）：Resendのキーの作成画面に有効期限の項目が無い。したがってキーは、こちらが差し替えるまで有効であり続ける。** 送信の経路にAmazon SESが入っている（34節）。**アカウントには複数のキーが存在し、全権限のキーが1本でもある限り、ドメインを限定したキーによる緩和は効かない**（15節、7-10）。【更新（2026-11-06）】キーを棚卸しし、使っていない2本（全権限の1本を含む）を消した。2026-11-06 の時点で、キーは本番の送信だけの権限の1本だけで、全権限のキーは無い（人が画面で見た。7-10a）。

【追記（2026-11-08）】`thermald` は入っているが動いていない（`inactive`。7-5a、2026-09-21 に見た）。物理の機械の温度を管理するもので、VPS では働かない見込み（推測。公式では見つけられなかった）。公式の説明は「Thermal monitoring and controlling daemon」（Ubuntu 24.04 のパッケージの頁 https://packages.ubuntu.com/noble/thermald 。2026-11-08 に読んだ。本番の 26.04 の頁ではない）。消さない（7-10c）。月次の点検で `inactive` を見ても異常ではない

### 定期的に発生するもの

- 通常更新（`-updates`）は自動適用されない。月1回程度、手動で `apt update && apt upgrade` を実行する必要がある
- ポートを開けるときはConoHaセキュリティグループとufwの2箇所を見る
- まとめトクは契約満了の7日前に自動更新・自動決済される。入金が確認できないとサーバーが削除される。クレジットカードの有効期限を管理し、満了日をカレンダーに入れる
  - 【注記（2026-10-24）】この契約の条件は、2026-08-19 の時点の記載である
- 監視は未設定。サーバーやサービスが停止しても検知されない
  - 【注記（2026-11-03）】7-9f で、外の監視は使わないと決めた（37節の【追記（2026-11-03）】）。代わりに、サイトが開けることなどを、下の月次の点検で人が確かめる。停止に気づくまで、最大16日かかる（人が受け入れた）
- バックアップは未設定。サーバー設定はこの手順書にのみ存在するため、手順書と実物のずれがそのまま復元できない範囲になる
  - 【訂正（2026-10-24）】「サーバー設定はこの手順書にのみ存在する」は成り立たない。本番の設定の正は本番にあり、この文書はその記録で、ずれうる（冒頭の「読み方」）。`.env` はこの文書にも無い（1節）。設定の正をどこに持つかは、持ち越しの台帳（41-12 の、Nginx の設定の正の行と、秘密の値の控えの行）で扱う
- PHPをアップグレードする際は、Nginxの設定が参照している `/run/php/php-fpm.sock` の指す先が意図したバージョンかを確認すること
- `php -v` / `php -m` はCLI側の情報である。FPM側の設定を確認するにはphpinfo()をブラウザから見る必要がある
  - 【訂正（2026-10-24）】FPM 側の設定を見るときは、`phpinfo()` ではなく、必要な項目だけを出すファイルを使う（16節）。`phpinfo()` はサーバーの構成をすべて公開するため
- 自動セキュリティ更新が実際に動いたかは、外から試せない。次のコマンドで記録を確認する：`sudo tail -50 /var/log/unattended-upgrades/unattended-upgrades.log`
- ライブラリ（libcurlなど）が更新されると、needrestartが影響を受けるサービスの再起動を扱う。**扱い方は3通りあり、どれになるかは出力を見ないと分からない。**
  - **自動で再起動する。** php8.5-fpmやnginxがこれにあたる。サービスの起動時刻が変わっていたら、この可能性を疑う
  - **再起動を先送りする。** 実測（2026-09-21）：`apt upgrade`の出力に`Service restarts being deferred:`の行が現れ、dbusの再起動が先送りされた。**このとき`/var/run/reboot-required`は立たない**（同日、該当なしを実測）。needrestartによる自動再起動も、9節が定める自動再起動も発動しないため、**次に何らかの理由でサーバーを再起動するまで、先送りされたサービスは古い状態で動き続ける。気づく経路は無い。** 実測（2026-09-23）：同じ行が再び現れ、このときは3件（dbus・networkd-dispatcher・unattended-upgrades）が先送りされた。**同日の再起動で3件とも解消した**
  - **カーネルについては、自動では扱わない。** 実測（2026-09-23）：カーネルが更新された回では、needrestartは再起動を検討するよう診断を出すだけで、何も再起動しなかった。**ただしこのときは`/var/run/reboot-required`が立つ**ため、9節が定める自動再起動の対象になる。先送りの場合と異なり、**気づく経路がある**

  推測：先送りされる理由は出力に現れない。dbusのように多くのサービスが依存する土台では、自動再起動の影響が大きいためだと考えられる。確認していない。

  **したがって、`apt upgrade`の出力は最後まで読むこと。**`Service restarts being deferred:`の行が現れた場合、先送りされたサービスを41-7に記録し、次に再起動する機会を意識すること。**この手順は2026-09-21と2026-09-23の2回、実際に機能した。**
- aptで導入したパッケージ（Composer、PHP、Nginx）は、セキュリティ更新の修正版が配られれば、unattended-upgradesで版が自動的に上がる。ただし、ソースも universe のパッケージ（Composer の一式）は、修正版が配られる保証が無い（32節。2026-10-21 に直した）。Node.js も以前はこの対象だったが、今は本番に無い（21節）。ビルド成果物の一致を検証した結果は、検証時点のバージョンに対するものであり、更新後も同じとは限らない
- ログインバナーが表示する更新可能パッケージ数は、生成時点のキャッシュである。実効値は`apt update`の後の`apt list --upgradable`で確認する。実際に、バナーが3件と表示していたときの実数は7件だった
  - 【注記（2026-10-24）】この「3件と7件」は、2026-08-25 の時点の記載である（その後の実測は、この節の下の、ログインバナーの件数の項目）
- grubが更新対象に含まれる場合は、作業者が見ている時間帯に自分で再起動して、起動することを確認する。`/var/run/reboot-required`は「再起動が必要か」を示すが「再起動して問題ないか」は示さない。ブートローダの破損は次の起動まで表面化せず、9節の自動再起動は19:00 UTC（日本時間の午前4時）に無人で走る
- 月次の`apt update && apt upgrade`のときに、証明書の残り日数もあわせて確認する（`sudo certbot certificates`）。ログイン時の警告と二重にしているのは、新しい習慣を作らず、既にある動作に乗せるためである
- 月次の`apt update && apt upgrade`のときに、ESM で入る修正もあわせて確認する（`pro security-status --esm-apps`）。esm-apps の対象のパッケージと、修正の有無と中身を確かめ、32節の露出に照らして判断する。ログイン時の表示には、ESM で入る修正の件数の行が出ていなかった（2026-10-21）ため、表示ではなくこのコマンドで見る
- 月次の`apt update && apt upgrade`のときに、開発環境の PHP と Composer の版が本番と同じかもあわせて確認する。開発のイメージは作った時点で固まるため、本番の PHP が自動更新で上がるとずれる。開発機で `./vendor/bin/sail build --no-cache` → `./vendor/bin/sail up -d` を行い、コンテナの `php -v` と `composer --version` を、本番の `php -v` と `composer --version` と比べる。作り直しで揃うはずなので、作り直した後も違うなら原因を調べる
- 月次の`apt update && apt upgrade`のときに、修正版が効いているかもあわせて確認する（2026-10-27 に足した）。`apt-cache policy php8.5-fpm nginx composer libbrotli1` で入っている版（Installed）を見て、`systemctl show -p ActiveEnterTimestamp php8.5-fpm nginx` で PHP-FPM と nginx の起動時刻を見る。**パッケージが上がっても、サービスは再起動するまで古いまま動く**（9節）。起動時刻がパッケージの更新（`/var/log/dpkg.log` の時刻）より前なら、9節の「Critical の告知に気づいたときの手順」で再起動する。【2026-10-27】更新の時刻は `zgrep -h -E ' upgrade (php8.5-fpm|nginx):' /var/log/dpkg.log* | sort -u | tail -n 4` で見る（ログが回転した `dpkg.log.1` と `dpkg.log.*.gz` も読むため、`zgrep` で `dpkg.log*` を読む）。行は「日付 時刻 upgrade パッケージ:アーキテクチャ 前の版 新しい版」の形で、いちばん下が最後の更新。何も出なければ、残っているログの範囲では更新されていない。実測（2026-10-27、使い捨ての `ubuntu:26.04` のコンテナで、apt で更新を入れ、`dpkg.log.1` と `dpkg.log.2.gz` を作って試した）：`2026-10-27 09:15:34 upgrade liblzma5:arm64 5.8.3-1 5.8.3-1ubuntu0.1` の形の行が、3つのファイルから読めた。`php8.5-fpm` と `nginx` はそのコンテナに入れておらず、名前の後ろに `:amd64` が付く形で出ることは確かめていない（推測。試した中では、アーキテクチャのあるパッケージには付き、`dpkg` 自身には付かなかった）。nginx と `libbrotli1` は、2026年10月の脆弱性（nginx の CVE-2026-15176、Brotli の展開の CVE-2026-111497）で、Ubuntu が 26.04 を「評価待ち」としていた（出典：Ubuntu の CVE のページ。2026-10-26 に確かめた）。直れば自動のセキュリティ更新で入るが、効いたかは起動時刻で確かめる。`composer` は、Ubuntu が CVE-2026-40261・40176 を直した版を出すのを待っている（台帳 41-7）。【2026-10-27】直ったかは、版の番号（2.9.6 以上か）では見ない。Ubuntu は版の番号を上げずに修正だけを取り込むことがある（PHP は 8.5.4 のまま `8.5.4-0ubuntu1.5` で直った。9節）。下の「修正版が来たかを CVE の番号で見る」の方法で見る。本番に `libbrotli1` が入っているかは確かめていない。入っていなければ、Installed は `(none)` と出る
- 月次の`apt upgrade`の前に、`sudo apt upgrade --dry-run` で、何が入れ替わるかを見る（2026-10-27 に足した）。grub・PHP（`php8.5-*`）・nginx・composer が含まれるかを見て、末尾の `Summary:` の行が `Removing: 0` であること（消されるパッケージが無いこと）を確かめる。grub が含まれていれば、上の grub の項目のとおり、作業者が見ている時間帯に再起動する。`Removing` が 0 でなければ、何が消えるかを読んでから進める。実測（2026-10-27、使い捨ての `ubuntu:26.04` のコンテナ）：apt 3.2 の `--dry-run` は、`Summary:` の下に `Upgrading: 4, Installing: 0, Removing: 0, Not Upgrading: 0` の形で出した
- 上の `apt-cache policy` では、`Installed` と `Candidate` が同じかも見る（2026-10-27 に足した）。違えば、取れる版がまだ入っていない（自動の更新がまだか、自動では入らない通常の更新）。セキュリティの修正版なら、9節の「Critical の告知に気づいたときの手順」で入れる
- **修正版が来たかを CVE の番号で見る**（2026-10-27 に足した）。版の番号では分からないことがあるため、パッケージの changelog に CVE の番号があるかで見る。今、待っているのは PHP の CVE-2026-115560（台帳 41-6）と、Composer の CVE-2026-40261・40176（台帳 41-7）

  【追記（2026-12-17）】PHP の CVE-2026-115560 は、修正版（`php8.5-fpm` 8.5.4-0ubuntu1.8）が入り、changelog に CVE の行があることを確かめた（2026-12-17、月次の点検。16節の【追記（2026-12-17）】。台帳 41-9）。**今、待っているのは Composer の CVE-2026-40261・40176（台帳 41-7）だけである。** 下のコマンドの PHP の行は、確かめ方の記録として残す

  入っている版に、修正が入ったかを見る（入れた後の確かめ。ネットワークは要らない）：

  ```bash
  zcat /usr/share/doc/php8.5-fpm/changelog.Debian.gz | grep -n 'CVE-2026-115560'
  zcat /usr/share/doc/composer/changelog.Debian.gz | grep -nE 'CVE-2026-40261|CVE-2026-40176'
  ```

  取れる版（`Candidate`）に、修正が入っているかを見る（入れる前の確かめ。changelogs.ubuntu.com への接続が要る）：

  ```bash
  v=$(apt-cache policy php8.5-fpm | awk '/Candidate:/{print $2}')
  apt changelog "php8.5-fpm=$v" | grep -n 'CVE-2026-115560'
  v=$(apt-cache policy composer | awk '/Candidate:/{print $2}')
  apt changelog "composer=$v" | grep -nE 'CVE-2026-40261|CVE-2026-40176'
  ```

  どちらも、行が出れば修正が入っている。何も出なければ入っていない（`grep` は何も出さずに終わる）。

  実測（2026-10-27、開発環境のコンテナ）：入っている `php8.5-cli` の `8.5.4-0ubuntu1.5` の `changelog.Debian.gz` には、PHP2Shell の CVE-2026-109618 の行があり、CVE-2026-115560 の行は無かった（`grep` は何も出さなかった）。本番に `/usr/share/doc/php8.5-fpm/changelog.Debian.gz` があるかは確かめていない。無ければ、同じソースの `php8.5-cli` のファイルで見る

  **`apt changelog` が使えない場合がある。** 実測（2026-10-27、使い捨ての `ubuntu:26.04` のコンテナ）：`composer` の `2.9.5-1` の changelog は取れ、CVE-2026-40261・40176 の行は無かった。`php8.5` の `8.5.4-0ubuntu1.5`（セキュリティの修正版）は `Changelog unavailable … (404  Not Found)` になり、取れなかった。セキュリティの修正版の changelog が、置かれてすぐには changelogs.ubuntu.com に無いことがあると読んでいる（推測）。`ca-certificates` が無い環境では https の取得に失敗した。本番から `apt changelog` を使えるかは、確かめていない。取れないときは、Ubuntu の CVE のページで 26.04（resolute）の状態を見る（https://ubuntu.com/security/CVE-2026-115560 、https://ubuntu.com/security/CVE-2026-40261 、https://ubuntu.com/security/CVE-2026-40176 ）。「Fixed」と版が書かれていれば、その版を入れる

  出典：`apt changelog` は「既定で、入っている版の changelog を出す。install と同じ指定（`パッケージ=版` など）ができる」（Ubuntu の man ページ apt-get(8)。https://manpages.ubuntu.com/manpages/resolute/en/man8/apt-get.8.html ）。そのため、取れる版を見るときは `=版` で指定する。入っている版と取れる版が違うときに、指定しないと入っている版の changelog が出ることは、確かめていない（同じ版のパッケージでしか試していない）
- **ログの最新のファイルは`laravel.log`ではない。** 2026-09-27に日ごとに分ける方式へ変えたため、**最新は`laravel-<日付>.log`である。**

  ```
  sudo tail -n 30 /var/www/portfolio/storage/logs/laravel-$(date +%F).log
  ls -lt /var/www/portfolio/storage/logs/
  ```

  **`laravel.log`というファイルは存在しない。** 切り替えの時点で`laravel-legacy-20260823-20260927.log`にリネームして退避した。**残したままにすると、更新されないファイルを「最新」と誤読するためである。**

  【注記（2026-10-24）】この「存在しない」は、2026-09-27 の時点の記載である

  **退避したファイルは、自動では削除されない**（推測：削除の対象は、日ごとの命名規則に合うファイルだけである。確認していない）。**2026-08-23から2026-09-27までの記録が入っており、履歴として残している。**

  **保持は35日である**（19節）。**月次の確認の間隔をカバーする長さだが、2ヶ月見なければ取りこぼす。**
- **捕まえていない例外は、捕まえた記録よりはるかに大きい。** 推定（2026-09-26〜27のファイルサイズの差分から算出）：**捕まえていない例外1件で約23,500バイト**（スタックトレースを含む）、**捕まえた記録1件で約400バイト。約60倍である。**

  **したがって、把握していない不具合で500が連続すると、ログは急に増える。** 日ごとに分ける方式にしている理由の1つである。
- **月次に行うことは3つある。**

  1. **サーバーの更新**（この節の手順に従う）
  2. **ログの確認**（上の手順）
  3. **問い合わせフォームから1通送り、届くことを確認する**

  **3の理由**：**ログに失敗の記録が無いことは、「送れる」ことの証明にならない。** 誰も送信を試みなければ、壊れていてもログには何も残らない。**実際に2026-08-23から約1ヶ月、問い合わせフォームが送信できない状態が記録されずに続いた**（30節）。

  この発動は、サーバー上の仕組みではなく、作業者のカレンダーの繰り返し予定に依存している。サーバー側には何も置いていない。したがってカレンダーの予定が消えれば、この節は動かないまま残る。その事実をここに書いておく。

  **予定は2つある。毎月17日に上の3つを行う（7-5d で毎月15日から移した）。毎月1日は、ログインして証明書の警告が出ていないかを見るだけで、上の3つは行わない。**

  **1日の予定を足したのは、確認の間隔を20日より短くするためである。間隔が20日を超えると、証明書の期限切れの警告（37節）を飛び越える経路が復活する。**

  【追記（2026-11-01）】7-9d で、毎月1日と17日の両方に、Google 検索での見え方の確かめを足した。検索の欄に `new.ikshowcase.site` と入れ、サイトが出るかと、結果に favicon が出るかを見る。Google は、条件を満たしても favicon が出るとは限らないとし、反映には数日から数週間かかるとしている（出典：Google Search Central の favicon の文書。https://developers.google.com/search/docs/appearance/favicon-in-search 。2026-11-01 に確認）。`favicon.ico` の中の画像は PNG 形式で、Google がそれを読めるかは確かめていない（7-7c）。出ないときの候補は、PNG の favicon を `<link>` で指すこと（台帳 41-9 の favicon の行）。

  Search Console は今は使わない（人）。所有の確認のためのレコードかファイルを、持ち続ける依存が増えるため。**再検討の条件：応募や案件の受注を始めて、検索での見え方を詳しく知りたくなったとき**

  【注記（2026-11-03）】この Google 検索の確かめは、月次の点検から外した（人）。2026-11-01 の点検で、サイトが出ることと favicon が出ることを確かめたため。上の Search Console の再検討の条件は、そのまま残す

  【追記（2026-11-03）】7-9f で、毎月1日と17日の両方に、次の4つを足した（人の判断。台帳 41-9 の監視の行）。外の監視を使わない代わりである（37節の【追記（2026-11-03）】）。

  1. **サイト**：ブラウザで `https://new.ikshowcase.site/` を開き、トップが表示されることを見る
  2. **転送**：ブラウザで `https://ikshowcase.site/` と `https://www.ikshowcase.site/` を開き、新しいサイトのトップに着くことを見る
  3. **ロリポップの apex の証明書の期限**：手元のターミナルで次を動かす。期限が近ければ、ロリポップの管理画面で証明書の更新の状態を見る

     ```bash
     echo | openssl s_client -connect ikshowcase.site:443 -servername ikshowcase.site 2>/dev/null | openssl x509 -noout -enddate
     ```

     実測（2026-11-03）：`notAfter=Jan 19 10:43:57 2027 GMT` が出た（終了コード0）。同じ証明書に `www.ikshowcase.site` も含まれる（`www` に同じコマンドを向けても同じ期限）

     【追記（2026-11-07）】使っていないサブドメインの公開を、ロリポップの側で外した（7-10b、人）。apex と `www` の証明書は、そのとき作り直されず、外した名前が SAN に残っている（2026-11-07 09:11 UTC に `openssl s_client` で見た。期限は上の実測と同じ 2027-01-19）。次の更新で、外した名前を除いて作り直される見込み（推測。確かめていない）。**作り直された後の月次の点検で、apex と `www` が開き、`new.` へ転送されることを見る**（上の2）。作り直されたことは、上のコマンドの期限が変わることで分かる。詳しい状態の一覧はリポジトリの外にある

     【結果（2026-12-17）】12-17 の点検で、apex の証明書が作り直されていた（期限 2027-03-01。人が上のコマンド（`openssl s_client`）で見た）。同じ点検で、人がブラウザで `https://ikshowcase.site/` と `https://www.ikshowcase.site/` を開き、新しいサイトのトップに着くことを見た。公開を外した名前が SAN から消えたかは見ていない

  4. **依存の脆弱性**：手元の開発環境のコンテナで、CI と同じ引数で動かす。push しない期間に出た勧告に気づくため

     ```bash
     ./vendor/bin/sail composer audit
     ./vendor/bin/sail npm audit --omit=dev --audit-level=high
     ./vendor/bin/sail npm audit --audit-level=critical
     ```

     実測（2026-11-03）：3つとも終了コード0。`composer audit` は「No security vulnerability advisories found.」、1つ目の `npm audit` は「found 0 vulnerabilities」、2つ目は moderate の12件を表示したが、critical は無く終了コード0（台帳 41-12 の依存の更新の方針の行）。終了コードが0でなければ、CI も赤になる状態なので、直す

  【追記（2026-11-03）】**2026-12-01 の点検で、ロリポップの契約が更新されたこと（新しい期限）を、ロリポップの管理画面で確かめる**（1回だけ）。契約の期限は 2026-11-30 で、自動更新は有効（人が管理画面で見た。2026-11-03）。自動更新は、登録した支払いの手段が有効でないと失敗しうる（推測。規約は確かめていない）。ロリポップの契約には、apex と `www` の転送、`learning-app`・`project-lite`、ロリポップの apex の証明書が頼っている。ドメイン（`ikshowcase.site`）の有効期限は 2027-04-23 で、自動更新は有効（人が管理画面で見た。2026-11-03）。一覧は `docs/operations.md` の「期限のあるもの」

  【結果（2026-12-01）】契約は更新された。スタンダードプランで、次の期限は 2027-05-31（人が管理画面で見た。2026-12-01）。この1回だけの確かめは済んだ。次の更新は、`docs/operations.md` の「期限のあるもの」の契約の行で見る

  【追記（2026-11-21）】**2026-12-01 の点検で、ロリポップのプラン変更が効いたことを確かめる**（1回だけ）。どれもロリポップの管理画面で見る。

  1. 契約が、スタンダードプラン・6か月で更新されていること（上の【追記（2026-11-03）】の「新しい期限」の確かめと一緒に行う）
  2. すべてのドメイン・サブドメインの PHP の版。変える前は、すべて 8.3 のモジュール版（人が管理画面で見た。2026-11-21）。変わっていたら、変わった版を記録する
  3. SSH が使えるようになっていること（管理画面の SSH の画面が使えること。つなぐのは ReLite の側で行う）

  背景：別のリポジトリ ReLite のサーバーの選定で、ロリポップのプランを、ライトプランからスタンダードプランへ、次の契約（2026-11-30 の更新）から6か月の契約で変えると決めた（人の承認。2026-11-21）。手続きは人が管理画面で行う。ロリポップのよくある質問「プラン変更の際の注意点はありますか？」によれば、プランを変えるとサーバーが移り、サーバーの番号と各言語のパスが変わる。作業の間はサイトの表示・SSH・cron が止まり、たいていは数分〜数時間（対話AI が 2026-11-21 に読んだ。Claude Code からは取得できず、確かめていない）。公式の仕様のページでは、ライトとスタンダードの PHP は「8.3（CGI版）・8.4（CGI版／モジュール版）・8.5（CGI版）」で、SSH はスタンダードプラン以上で使える（Claude Code が 2026-11-21 に読んだ）。移った先では PHP の版が切り替わるおそれがある（推測）。12/1 の点検で1回だけ行うのは、サーバーが移るのが 11/30 の見込みで、PHP の版と SSH の確かめは移設に伴うものだから。

  apex と `www` の転送、ロリポップの apex の証明書は、この節の毎月の確かめがそのまま見る。今回のプラン変更は、`docs/operations.md` の2行の見直しの条件「ロリポップの契約を変えるとき」にあたるが、行は変えない（転送と証明書の仕組みは、プランを変えても変わらない見込み。推測。12/1 の毎月の確かめで、開けることと転送を見る）。決めたことの正の記録は、ReLite の `docs/decisions.md` の「2-1 サーバーの選定」の項。一覧は `docs/operations.md` の「期限のあるもの」

  【結果（2026-12-01）】人が管理画面で見た（2026-12-01）。この1回だけの確かめは済んだ。

  1. 契約：スタンダードプランで更新された。次の期限は 2027-05-31（上の【追記（2026-11-03）】の【結果（2026-12-01）】）
  2. PHP の版：すべてのドメイン・サブドメインが、8.3 のモジュール版のまま。上の背景の公式の仕様の読み（スタンダードプランの 8.3 は CGI 版だけ）とは合わない。サーバーがまだ移っていないのか、読みか表示が違うのかは分からない。`learning-app`・`project-lite` は開いた。扱いは ReLite の側で決める
  3. SSH：管理画面の SSH の画面が使える

  あわせて、apex と `www` の転送と、ロリポップの apex の証明書（期限は 2027-01-19 のまま）も、毎月の確かめで問題なかった

  【追記（2026-11-04）】**2027-02-17 の点検で、ConoHa の VPS の契約が更新されたこと（新しい満了の日）を、ConoHa の管理画面で確かめる**（1回だけ）。契約の満了の日は 2027-02-19（人が管理画面で見た。2026-11-04）。この節の「定期的に発生するもの」のとおり、満了の7日前に自動で更新される。一覧は `docs/operations.md` の「期限のあるもの」
- **セキュリティ更新は自動で当たる。通常の更新は手で当てる。**

  実測（2026-09-27）：`unattended-upgrades`の`Allowed origins`に、通常の更新の配布元が含まれていない。**セキュリティの配布元は含まれている。**

  **そして効いていることを実測で確認した**（2026-09-25：4件を自動で適用した記録がログにある）。

  **手動のままにしている理由**：通常の更新には土台に近いものが含まれる（2026-09-27には標準のコマンド群の入れ替えがあった）。**自動で当てると、この節の「出力を最後まで読む」という運用が成立しなくなる。**
- **ログインバナーに出る更新の件数は、判断に使わない。** 実測（2026-09-21から2026-09-27）：**4回とも実数と一致しなかった**（バナー5／実数7、バナー14／実数10、**バナー2／実数11**、バナー0／実数4）。

  **特に3例目では、バナーが2件と表示している一方で、実数は11件あり、うち1件はセキュリティ更新だった。** バナーの少なさを見て見送ると、取りこぼす。
- **`Service restarts being deferred:`に現れるサービスの組み合わせには、再現性がある。** 実測：2026-09-23と2026-09-27で、**まったく同じ3件だった**（`dbus`・`networkd-dispatcher`・`unattended-upgrades`）。

  **どちらの回も、再起動で3件とも解消した。**
- **画像を差し替えるときは、同じファイル名に上書きしない。** 新しい名前で追加し、コンテンツや設定の参照を書き換え、古いファイルは同じコミットで消す（7-7a で決めた）。

  **理由**：`/images/` のファイル名には内容のハッシュが無い（39節）。同じ名前のまま中身を変えると、ブラウザのキャッシュに古い画像が残りうる。og:image を取得した外部のサービスにも古い画像が残りうる（推測：外部のサービスが og:image を保存することは確かめていない）。名前を変える形にしておけば、7-7d で `/images/` に長いキャッシュの期限を付ける余地も残る。

  変換（13節）で作る webp は変換元の名前を引き継ぐため、変換元を新しい名前で置けば足りる。実測（2026-10-11、git の履歴）：これまでに同じ名前で中身を上書きした画像は、OGP 既定画像の1件だけである（7-2）。

  **例外**：ブラウザや OS が決まったパスで取りに来るファイル（`/favicon.ico`、`/apple-touch-icon.png`）は、同じ名前のまま差し替える（7-7c）。名前を変えると取りに来てもらえない。Google 検索も favicon の URL を頻繁に変えないよう求めている（出典：Google Search Central の favicon の文書。2026-10-13 に確認）。条件：この2つには長いキャッシュの期限を付けない（同じ名前で差し替えたとき、古い画像が長く残らないように。7-7d で扱う）。`<link>` からだけ指すアイコンの SVG（`favicon-v1.svg`）は、この項目の規則に従う。差し替えるときは新しい名前（`favicon-v2.svg` など）で置き、`resources/views/app.blade.php` の `<link>` を書き換え、古いファイルを同じコミットで消す。

  **この規則が、`/images/` の7日の期限を支えている**（39節、7-7d）。規則を守れば、差し替えた画像は新しい名前で配られるため、期限の長さは古い画像の残りに効かない。規則を破ったときに閲覧者の手元に古い画像が残るのは、最長で7日である。例外の2つ（`/favicon.ico`・`/apple-touch-icon.png`）は、使う前に毎回確かめさせる指示（`no-cache`）にした（39節）。長いキャッシュの期限を付けないという 7-7c の条件は、これで満たされた。
- **og:image の画像は `public/images/og/` に PNG（1200×630）で置く。** 既定は `og/site.png`（全ページ共通）。作品ごとに替えるときは `og/works/<slug>.png` に置き、作品の front matter の `ogImage` で指す。その作品詳細と、同じ slug の開発ログが替わる（7-7b）。

  **理由**：SNS のプレビューの bot の一部は webp に対応しない（推測：`OptimizeImages` のコメントに依拠し、確かめていない）。そのため og 用の画像は変換（13節）の対象外にしている。`ogImage` は png/jpg 以外をコンテンツの検証で弾く。

  【注記（2026-11-01）】7-9d で、LINE の自分のトークに URL を送って確かめた（人）。スマートフォンでは og:image（png）が出た。PC の画面では画像が小さく、代わりにタイトルと説明が別枠で出た。webp に対応しない bot がある、という上の前提は、今も確かめていない（LINE で webp は試していない）。X は確かめていない（台帳 41-7）

  `og/site.png` の文字は作品 portfolio-engineer の `title` と `summary` の写しなので、`summary` を変えたら作り直す。作り直しを忘れたことに気づく経路は無い（テストも検査も、画像の中の文字までは見ない）。これは受け入れている。再検討の条件：`summary` を変えたのに作り直しを忘れたことが、一度でも起きたとき。

  `og/site.png` は作品1件（このサイト自身）を紹介する画像で、作品に結びつかないページ（トップ・Works 一覧・About・Contact、作品と同じ slug を持たない開発ログ）の既定にもなっている。作品が1件の今は食い違わない。再検討の条件：2件目の作品を公開するとき、作品に結びつかないページの既定の画像を見直す（見直した結果、そのままでよいと判断することもありうる）。気づく経路：人が気づく。作品を足すときに目に入るよう、下の作品を足すときの注意にも書いた。
- **作品の `thumbnail` は正方形（1200×1200）で作り、要素は横の中央（x≈120〜1080）、縦は上から約35〜56%（y≈420〜670）にまとめる。** Works 一覧のカードは画像をカードの幅の正方形（PC の3列では 4:5 の枠。左右が少し切れて 1.25 倍に写る）として上端に置き、ショーケースは中央で切り抜く。どちらも下に文字が乗り、上から1/2の位置から暗くなる（7-7b。`WorkCard.tsx`・`FeaturedShowcase.tsx` のコメント）。

  **理由**：カードの比率は幅で変わる（実測（2026-10-12、開発環境で幅 375〜1600px）：Works 0.71〜1.09、ショーケース 0.82〜1.69）。この範囲に置けば、どの幅でも要素がカードの文字より上に収まる。Works のカードの技術のタグは1行だけ見えるので、`technologies` は主な技術から書く。
- **作品の `metrics` は実態の写しである。** portfolio-engineer の `metrics`（CI の検査の項目・テストの件数・手順書の節）は、`ci.yml`・`php artisan test`・この手順書を変えたら直す。作品詳細の gallery の画像（`work-detail.webp`）にも写っているので、撮り直す（7-7b。テストを21件から24件にしたときにずれた）。
  - 【注記（2026-10-24）】今の gallery の画像の名前は `work-detail-v2.webp` である（作品の front matter）。撮り直す時期は、持ち越しの台帳 41-5 による（apex への切り替えの前に1回。2026-10-23 に決めた）
  - 【注記（2026-10-30）】3つ目の「手順書の節」は、7-9b で「本番運用 2026.8〜」（本番の運用を始めた月）に替えた（`3c8657b`）。写しは、CI の検査の数（`ci.yml`）とテストの件数（`php artisan test`）の2つになった。本番運用は始めた月で、変わらない（根拠は35節・36節の日付）。作品詳細の画像は 7-9a と 7-9b で撮り直し、今の名前は `work-detail-v5.webp`。上の注記（2026-10-24）の名前と撮り直す時期は、その時点のもの（7-9 では apex を切り替えない。38節の【追記（2026-10-30）】）。写しと画像のずれの扱いは、台帳 41-15
  - 【注記（2026-11-04）】7-9g で、`metrics` は今の3つのままにし、テストや CI の段を変えるコミットで、同じく `metrics` の数も直すと決めた（人。`docs/development.md` の4節）。**数が変わっただけでは、作品詳細の gallery の画像は撮り直さない**（画面の写真は撮った時点のもの）。上の「撮り直す」は、この条件から外した。決めた理由は台帳 41-9
- **作品を足すときの注意。** `thumbnail` は上の作り方に従う。og:image を作品ごとに替えるなら `ogImage` を書く（書かなければサイトの既定）。`technologies` は主な技術から書く。**2件目の作品を公開するときは、作品に結びつかないページの既定の og:image（`og/site.png`）を見直す**（上の og の記述）。追加した後、トップと Works 一覧の見え方が変わるので、`gallery` の撮り直しの条件（41-9）に当たるかを確かめる（7-7b）。**作品を非公開にする（`status` を `非公開` にする）ときは、同じ slug の開発ログも `draft` にするかを決める。** 作品の詳細は404になるが、開発ログは自分の `draft` だけで決まり、表示されたまま残る（作品へのリンクだけが消える）。コードでは結びつけていない（7-8b-5）。
  - 【注記（2026-10-29）】作品が2件以上になったら、トップのショーケースの切り替えをブラウザで確かめる。前後のボタン・ドット・キーボードの ← →・カウンターの数字が、送るたびに合うかを見る。7-8c で切り替えの仕組みを書き直した（`resources/js/hooks/useCarousel.ts`。作品詳細の gallery と共通）が、ショーケースは作品が2件以上のときだけ出るため、ブラウザではまだ確かめていない。作品詳細の gallery の分は確かめてある（2026-10-25）。台帳 41-5 から移した（7-9a）

### 依存の更新の方針（2026-11-09 に足した。7-10d）

開発が止まり、運用だけになった期間に、依存の欠陥や古さに何で気づき、何を基準に上げるかを決めた（人の判断、2026-11-09）。

**気づく経路は、この節の月次の点検の監査（`composer audit`・`npm audit`。上の【追記（2026-11-03）】の4）だけにする。** Dependabot の通知も、決まった日時に動く CI も入れない。

- CI の監査は push のときにしか動かない。これまで CI で気づいた依存の欠陥は、どれも別の用事の push で分かった（台帳 41-9 の、依存の更新の方針の行）。運用だけの期間には、push がほぼ無い
- Dependabot の通知の中身は、月次の点検の監査で知れることとほぼ同じで、違いは早さ（最大16日の遅れ）だけである。16日の遅れは、7-9f で外の監視を使わないと決めたときに受け入れた幅である（37節の【追記（2026-11-03）】）。このサイトはデータベースを持たず、利用者の情報を保存しない。通知を足すと、来たら見る・判断する仕事が増える（人）
- 決まった日時に動く CI は、公開リポジトリで60日間リポジトリに動きが無いと、自動で止まる（出典：GitHub の文書 https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/disabling-and-enabling-a-workflow 。2026-11-09 に確かめた）。止まる条件が、運用だけの期間と重なる

**上げるときの基準**

1. 月次の監査で見つけた欠陥は、本番の依存で high 以上なら、すぐに単独で上げてデプロイする（依存が変わるコミットは単独でデプロイする。30節）。それ以外は、次にコードを触るときにまとめて上げる
2. それ以外の小さな版・中くらいの版（例：PHP の 8.5.4 → 8.5.5、Laravel の 13.8 → 13.9）は、運用の間は上げない。次にコードを触るときにまとめて上げる
3. 大きな版（サポートの期間が別になる区切り。PHP は 8.5 → 8.6、Laravel は 13 → 14、Node は LTS の 24 → 26、Ubuntu は LTS の 26.04 → 28.04）は、**サポートが切れる日の半年前を、上げ終える期限にする**

理由：上げるたびに、壊れる危険と手間がある。開発が止まっている間は、変えないことの価値が大きい。大きな版の期限を半年前にするのは、上げる作業で問題が出ても立て直す余裕と、作業に充てられる時間が限られることを見込むため（人）。

**大きな版の期限**

| 対象 | サポートが切れる日 | 上げ終える期限 | 出典（2026-11-09 に確かめた） |
| --- | --- | --- | --- |
| Ubuntu 26.04 LTS（本番の OS。本番の PHP・Nginx を含む） | 2031年5月（標準のセキュリティの保守） | 2030年11月 | https://ubuntu.com/about/release-cycle |
| Laravel 13 | 2028-03-17（セキュリティの修正。不具合の修正は 2027年の第3四半期まで） | 2027-09-17 | https://laravel.com/docs/13.x/releases |
| Node.js 24（CI と開発のビルドだけで使う。本番には無い） | 2028-04-30（2026-10-20 から Maintenance の段階） | 2027-10-30 | https://github.com/nodejs/Release |

**本番の PHP は、Ubuntu の日付で考える。** 本番の PHP は Ubuntu の配布の 8.5（`php8.5-*`）で、修正を届けるのは Ubuntu である。そのため、php.net の 8.5 の日付（セキュリティの修正は 2029-12-31 まで。出典：https://www.php.net/supported-versions.php 。2026-11-09 に確かめた）ではなく、Ubuntu 26.04 の日付で考える。

- Ubuntu の標準のセキュリティの保守の対象は、main のパッケージである（出典：上の release-cycle の頁の「CVE patches for packages in the Main repository」）
- `php8.5-cli` は main、`php8.5-fpm` は universe にある（出典：https://packages.ubuntu.com/resolute/php8.5-cli 、https://packages.ubuntu.com/resolute/php8.5-fpm 。2026-11-09 に確かめた）
- `php8.5-fpm` は、main の `php8.5-cli` と同じ元（ソースパッケージ `php8.5`）から作られる。そのため、元が直されれば一緒に直る見込みである（**推測。確かめていない**。32節の推測と同じ。台帳 41-7）

**再検討の条件**

| 判断 | 再検討の条件 |
| --- | --- |
| 気づく経路を月次の点検の監査だけにする | サイトが扱うものが変わるとき（利用者の入力を保存する、データベースを持つなど）／運用の方針（37節の、外の監視を使わない判断）を見直すとき／開発を再開して push が増えたとき（CI の監査がまた働く） |
| 上げるときの基準 | 期限の前に、上げる作業が1つのカードに収まらないと分かったとき／半年の余裕で足りなかったことが一度でもあったとき |

期限は、運用の一覧（`docs/operations.md`）の5節にも載せた。CI の action と `ubuntu-latest` の扱いは、30節の「CI ワークフローの整理（7-4g）」の【追記（2026-11-09）】にある。

【追記（2026-11-14）】CI の監査（`composer audit`）は、重さに関わらず1件でも赤になる。この方針に従って今は上げない欠陥は、`composer.json` の `config.audit.ignore` に理由つきで外し、上げたときに外した設定も消す。

- 最初の例：GHSA-63hm-g96r-2m2q（`laravel/framework`、Low。`Concurrency::run()` を使っていないため当たらない）
- 2つ目の例（2026-12-01。12-01 の月次の点検で見つけた）：Symfony の5件。どれも本番の依存で、Symfony の公式のページに重さが書かれておらず、GitHub の勧告のデータベースを CVE の番号で探しても出てこなかった（2026-12-01）。`config.audit.ignore` の ID は CVE の番号で書いた（Composer 2.9.5 で、CVE の番号で外れることを確かめた）
  - CVE-2026-133743（`symfony/http-kernel`）：inline fragments（Twig の `render()`・ESI）と Twig の `asset()`・`absolute_url()` を通らないため当たらない。Laravel の `asset()` は Laravel 自身の `UrlGenerator` で作る
  - CVE-2026-133751・CVE-2026-133755（`symfony/mailer`）：本番は `smtps`・465 の implicit TLS で送る（19節）。勧告は implicit TLS を当たらないとする。2026-12-01 に、人が本番の `MAIL_SCHEME`・`MAIL_PORT` を確かめた
  - CVE-2026-133746・CVE-2026-133754（`symfony/routing`）：Laravel の `route()`・`url()` は Symfony の `UrlGenerator` を通らないため当たらない。ホストの placeholder を持つルート（`domain`）も無い
  - 直った版は、3つとも 8.1.12（`symfony/http-kernel` は、上げると `symfony/http-foundation` も上がる）。`laravel/framework` は上げなくてよい（`composer update --dry-run` で確かめた。2026-12-01）
  - 再検討の条件（この5件）：メールの送り方を変えるとき（STARTTLS・587 や `require_tls` を使う、Resend の API に変える、など）／Symfony の fragments・`asset()`・`UrlGenerator` を通るコードを足すとき（Twig や Symfony の FrameworkBundle を入れる、ルートに `domain` を足す、など）
- Composer の公式のドキュメントは、新しい書き方 `config.policy.advisories.ignore-id` を挙げ、`config.audit.ignore` を Deprecated としている。しかし、開発環境の Composer 2.9.5 は新しい書き方を読まなかった（2026-11-14）。Composer を上げるときに、書き方を見直す。古い書き方が読まれなくなれば、CI の監査が赤になって気づける
- 再検討の条件：次にコードを触るとき（上げて、外した設定を消す）／`Concurrency` を使うコードを足すとき／キューの接続を `background` にするとき／Composer を上げるとき（書き方を見直す）
- 気づく経路：月次の点検の監査は、外した勧告を出さなくなる。外した設定は `composer.json` にあり、次にコードを触るときに目に入る

【追記（2026-12-17）】12-17 の月次の点検で、本番の依存に high を含む勧告（`composer audit` で外していないもの71件。`laravel/framework`・Symfony の各部品・`guzzlehttp/guzzle` など）が見つかった。上の「上げるときの基準」の1に従い、すぐに単独で上げた（人と対話AI の判断、2026-12-17）。

- 上げ方：勧告のあるパッケージだけを、依存ごと上げた。**大きな版は変えない形**にした（`laravel/framework` 13.34.0 → 13.48.0、Symfony は 8.1 の中で 8.1.15、`guzzlehttp/guzzle` は 7 の中で 7.19.1。動いたのは58件）。何も留めずに `composer update` すると、guzzle が 8 に、Symfony が 8.2 に上がり、大きな版の変更が6件になった（`brick/math`・guzzle の系列4件・`hamcrest/hamcrest-php`）。運用の間は、壊れる危険の大きい大きな版の変更を避けた。Symfony 8.2 と route のキャッシュの組み合わせの不具合（Laravel 13.48.0 で直った）も避けられる。留め方は `composer update` の `--with` で、その1回だけの制約である。`composer.json` には残らないので、次に何も付けずに `composer update` すると、guzzle 8・Symfony 8.2 に上がる
- 上の【追記（2026-11-14）】の「上げたときに外した設定も消す」に従い、`config.audit.ignore` の6件（最初の例の1件と、2つ目の例の5件）を消した。中身が空になったので、`config.audit` の項目ごと消した。上げた後の `composer audit` は0件（`--no-dev` も0件）。2つの例の記述は、経緯として残す
- **外した設定の再検討の条件は済んだ。** 上の「再検討の条件：次にコードを触るとき（上げて、外した設定を消す）／`Concurrency` を使うコードを足すとき／キューの接続を `background` にするとき」と、2つ目の例の「再検討の条件（この5件）」は、設定を消したので、もう当たらない。「Composer を上げるとき（書き方を見直す）」は、次に外すときの書き方（`config.audit.ignore` か `config.policy.advisories.ignore-id` か）の話として残る
- コミット：`cd440cf`（`composer.json`・`composer.lock`）。人が 2026-12-17 にデプロイした。CI が赤のまま押した（30節の「起動する人が確認すること」の【追記（2026-12-17）】）。デプロイの後に、`Deploy` の `build`・`deploy`・`verify` が緑で、トップの表示、ブラウザのコンソールに CSP のエラーが無いこと、問い合わせのメールが届くことを、人が確かめた
- `vite` の critical（GHSA-p4f5-76q4-ffq7。外に開いた開発用のサーバーでコードを動かせる）は、開発の依存なので、上げるときの基準の1には当たらない。それでも CI の監査（`npm audit --audit-level=critical`）が赤になるので、`vite` を 8.1.6 → 8.1.7 に上げた（コミット `407e0f9`。`package.json` の1行と `package-lock.json` の17件）。Composer とは別のコミットにした。**`407e0f9` はデプロイしなかった**（人と対話AI の判断、2026-12-17）。上げる前と後で、`npm run build` の出力（27ファイル）の名前と大きさが1つ残らず同じで、本番に配るものが変わらないため。勧告は開発用のサーバーについてのもので、本番には当たらない。本番は `cd440cf` のままで、`407e0f9` は次のデプロイで入る（`package-lock.json` が変わるので、30節の「デプロイの前後に人が行うこと」の手順1 の、依存が変わるコミットに当たる）

### 維持依存の索引

ある節が達成した状態が、別の節の手順を実行し続けなければ保たれない関係がある。実行が止まらないため、失敗しても気づきにくい。以下はその一覧である。**復旧する手順はこの表に書く。** 索引を見るのは「失われた」と気づいたときであり、そのとき手順が手元にある方が使えるためである。判断の理由（なぜその形を選んだか）は元の節に置く。

| 維持依存 | 失われる契機 | 回復する手順 |
| --- | --- | --- |
| 19・23節 → 30節 | デプロイのたび。`composer install` が `bootstrap/cache/config.php` を削除する。`route:cache` を忘れると、`routes-v7.php` は残るため古いルートを黙って配信し続ける | 30節のキャッシュ生成（`config:cache` / `route:cache` / `view:cache`）。7-4b の段階2で `bin/deploy.sh` に組み込み、実行を自動化した。人が忘れる経路は消えたが、**維持依存そのものは残っている**（スクリプトを実行し続ける必要がある）。自動化と消滅は別である |
| 35・36節 → 37節 | certbotの自動更新（約60日ごと）。Nginxは起動時とreload時にしか証明書を読まない（37節・推測）ため、更新後も古い証明書を提示し続ける | 37節のdeploy hook（自動で走る） |
| 16節 → （手動確認） | PHPのメジャーバージョンアップ。Nginxが指す`/run/php/php-fpm.sock`（alternatives経由）と、PHP-FPMが待ち受ける`/run/php/php8.5-fpm.sock`（バージョン固定）がずれる | 手動確認（この節の「定期的に発生するもの」に記載） |
| 16節 →（条件付き。未発生） | `opcache.validate_timestamps`を0に変更した場合、デプロイのたびにPHP-FPMのreloadが必須になる | 現状は既定の1のため発生していない。7-4f で実測のうえ再検討し、`1`のまま維持すると判断した（再検討すべき条件は16節に記載） |
| 30節 → bin/deploy.sh | `bin/deploy.sh` に段階を足したり順序を変えたりしたとき。30節の手順一覧が古くなる | 無い。人が両方を直す必要がある |
| 30節・21節 → ci.yml と deploy.yml の build ジョブ（7-4e） | 本番に載るビルドは `deploy.yml` の `build` ジョブが作る。`ci.yml` が検証するのは `ci.yml` 自身の build ステップ。両者の `npm` コマンドやステップの構成がずれると、CI が緑でも本番に載る成果物が検証したものと違いうる（Node の版は7-4gで両方とも `engines` から読むようになり、ここではずれなくなった） | 21節に記載（片方を変えたらもう片方も合わせる） |
| 30節 → `authorized_keys` の `command=`（7-4d） | `bin/deploy.sh` を移動・改名したとき。サーバーの `~/.ssh/authorized_keys` にある `command=` のパスがずれ、CI からのデプロイが失敗する。この行はリポジトリの外にあり、`git pull` では追随しない | サーバーで `authorized_keys` の `command=` のパスを手で直す<br>【注記（2026-10-24）】今は手作業の `git pull` をせず、`bin/deploy.sh` が `git fetch` と `git merge --ff-only` で取り込む（30節）。リポジトリの外の行がそれでは追随しないことは、今も成り立つ |
| 30節 → GitHub secrets の `SSH_HOST` と `SSH_KNOWN_HOSTS`（7-4d） | ssh の接続先ホストを変えたとき（7-9 で独自ドメインへ切り替える場合を含む）。`SSH_HOST` だけ変えて `SSH_KNOWN_HOSTS` を変えないと、`deploy.yml` の `StrictHostKeyChecking=yes` が新しいホスト鍵を拒否して接続できない。【注記（2026-10-30）】7-9 では apex を切り替えず、公開する名前も変えない（38節の【追記（2026-10-30）】）。`SSH_HOST` が名前か IP アドレスかは記録に無いが、どちらでも 7-9 で変える必要は無い | GitHub の secrets で両方を同時に直す |
| **Resend のアカウントと API キー** | アカウントの停止、キーの失効または削除、無料枠の条件の変更 | **未確認。** キーの再発行で戻る見込みだが、確かめていない。**アカウントごと失った場合は、別の送信サービスに切り替え、DNS の認証用レコード（34節）を新しいサービスのものに置き換えることになる**<br><br>【更新（2026-11-06）】**キーを失ったとき（失効、削除）**：Resend の画面で、権限を Sending access、対象のドメインを `ikshowcase.site` に絞ったキーを作る → 本番の `.env` の `MAIL_PASSWORD` を書き換える（19節）→ `config:cache`（23節）→ 問い合わせを1通送り、届くことを見る → 古いキーが残っていれば消す。**この経路は確かめた**：2026-09-23 の初めの設定（7-5b）で、キーを作り、`.env` に入れ、`config:cache` をし、1通送って届いた（そのときの1通は `tinker` から送った。フォームから届いたのは 7-5c）。今回、キーを差し替えて確かめ直してはいない。キーは 2026-11-06 の時点で1本だけである（ほかの2本を消した。7-10a）。全権限のキーは置かない。全権限のキーは、ログインを通らずに、ドメインやキーを含むあらゆるものを作り・消し・読み・変えられるため（権限の種類は 2026-09-23 に公式の文書で調べた。7-5b）。**アカウントごと失った場合は、上の記述のまま未確認である** |
| 38節 → ロリポップの `SocialTech/.htaccess` と `www` の公開フォルダ（7-9c） | ロリポップの側の操作や設定の変更で、`.htaccess` の転送の2行が消えたとき、または `www` の公開フォルダが変わったとき。こちらから自動で気づく経路は無い | 38節の【追記（2026-10-31）】の写しの2行を、`SocialTech/.htaccess` の先頭に書き直す（パーミッションは 644）。`www` の公開フォルダを `SocialTech` に戻す。確かめは同じ追記の表のとおり、外から `curl -sI` で見る |
| **ムームードメインで管理しているドメイン** | **更新の失敗（支払い、期限切れ）** | **未確認。** 期限切れの後に一定の猶予があり、その間は延長で戻ると理解しているが、**猶予の期間を確かめていない。** 猶予を過ぎると第三者が取得しうるため、**回復できない場合がある**<br><br>【更新（2026-11-06）】公式の案内で調べた（2026-11-06）。`.site` の回復の期間は、**期限の後30日**（2024-03-18 から。それまでは40日）。出典：https://muumuu-domain.com/information/news/5217 （対象の TLD の一覧に SITE がある）。回復の手数料は、`.site` を含む群で ¥37,500 と読めたが、取得したページの文字化けで、金額の列の見出しを読み取れていない（推測）。出典：https://muumuu-domain.com/?mode=recovery_contract 。公式の案内の言い方は「回復」で、回復の手数料は通常の更新の費用とは別にかかる（https://muumuu-domain.com/?mode=info&id=5496 ）。**通常の料金で更新できる期間は、`.site` について公式では見つけられなかった**（サポートのページは取得できなかった）。ドメインは自動更新にしている（期限は `docs/operations.md` の5節） |

22・29・38節 → 30節（権限）の3本は、7-4b で解消した。案Bにより、権限が作られる時点で満たされるようになり、維持する必要そのものが無くなった（自動化ではなく消滅）。

`21節 → （回復手順なし）`（Node と npm の版が上がると、ビルド成果物が環境をまたいで一致するという実測が成り立たなくなる）の1本は、7-4e で解消した。ビルドを行う場所が CI の1か所になったため、環境をまたいで一致するという実測の要件そのものが無くなった（自動化ではなく消滅）。かわりに 7-4e で `ci.yml` と `deploy.yml` の build を揃える依存が1本増えた（上の表）。

この索引は、節を追加・変更したときに手で直す必要がある。索引そのものが維持依存を持っている。

---

## 41. 未実施・保留

持ち越しの台帳は `docs/ledger.md` へ移した（2026-10-18）。台帳の小節の番号は変えていない。
