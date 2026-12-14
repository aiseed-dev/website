<!--
投稿先: Qiita(Claude Code Advent Calendar 2026、12 月 15 日の枠 https://qiita.com/advent-calendar/2026/claudecode)
題: AI が優秀になりすぎた ── システムを AI で分けて作り、Claude Mythos で確かめる
タグ: ClaudeCode、Claude、Mythos、セキュリティ、AI駆動開発
状態: 下書き(2026-12-15 投稿予定)
下の本文を、そのまま Qiita に貼る。
-->

この記事は、Claude Code Advent Calendar 2026 の 15 日目の記事です。

12 月 8 日の記事[^1]では、Claude Code で作ったアプリを運用しようとして見えた 6 つの課題を書きました。今回はその続きとして、1 つの筋に絞って書きます。

**AI が、脆弱性を見つけるのに優秀になりすぎました。1 つの脆弱性で全部に届く「分けていない作り」は、もう持ちません。分けて守る仕組みは、これまで人が作るにはコストが高すぎました。今は AI で分けて作り、Claude Mythos で確かめる事が出来ます。**

ちょうど今日、2026 年 12 月 15 日は、Mythos を使うための審査プログラム（Cyber Verification Program）の条件が変わる日です。この記事を読み終えて、自分のコードや設定を Mythos で検査し始められる所までをまとめました。

## 1 つの間違いが全部に届く ──「分けていない作り」の危険

人が書いたコードには、間違いがあります。それは仕方がない事であり、書いた人を責める話ではありません。

私が本当に危ないと考えているのは、**その 1 つの間違いが、システム全体に届いてしまう「分けていない作り」**の方です。身近な 4 つの例を見てみます。

### WordPress: プラグインと全データが分かれていない

2025 年に WordPress の周辺で新しく見つかった脆弱性は **11,334 件**にのぼります（`11,334 new vulnerabilities were found in the WordPress ecosystem in 2025`）[^2]。その **91%** はプラグインによるもので、WordPress 本体で報告された脆弱性はわずか **6 件**、しかもどれも優先度の低い問題でした（`There were only 6 vulnerabilities reported in the WordPress core, but these were low priority issues.`）[^2]。

つまり、本体にはほぼ脆弱性が無く、脆弱性はたくさんの人が書いたプラグインに集まっています。ところが WordPress では、データベースに入る ID とパスワードが設定ファイルに書かれており、プラグインの脆弱性 1 つでそれを読めてしまいます[^3]。データベースにはサイト全体のデータが入っており、管理画面も同じマシンにあります[^3]。多数のプラグインが、全部のデータと同じ場所で動いている作りです。

「自分のサイトには、攻撃されても盗まれて困る物が無い」と言う人もいます。しかし、乗っ取られたサイトが**サイトに来た人（自分の客）を攻撃する拠点として使われる事**が大きな問題だと、私は見ています。実際、ニュージーランド政府の NCSC は「ClickFix」という手口に注意を促しています[^4]。乗っ取られたサイトが、来た人に偽の CAPTCHA や Cloudflare の確認画面を見せます。そして、来た人自身に悪いコマンドを実行させて、情報を盗むマルウェアを入れます。この手口には、乗っ取られた WordPress のサイトがよく使われる、と NCSC は書いています（`ClickFix campaigns commonly use compromised WordPress websites to deliver their malware.`）[^4]。自分のサイトだけの問題では済みません。

### VBA: 文書とプログラムが分かれていない

Office の VBA マクロは、文書の中に入れたプログラムであり、文書を開いた人の権限で動きます[^5]。しかも VBA からは Windows の DLL の関数を呼び出せます（`declare references to external procedures in a dynamic-link library (DLL)`）[^6]。

Microsoft 自身も、VBA マクロは悪意のある人がマルウェアやランサムウェアを入れるよくある経路だと説明しており（`VBA macros are a common way for malicious actors to gain access to deploy malware and ransomware.`）、2022 年からインターネット経由のファイルのマクロを既定で止めています[^7]。ただし、これは入り口で止めているだけで、文書がプログラムを運ぶ作り自体は変わっていません[^5]。文書とプログラムが分かれていないままです。

### 基幹システム: 見える範囲を画面側だけで分けている

私はこう見ています。企業の業務システムや基幹システムも、殆どが同じ「分けていない作り」です[^3]。しかも入っているデータは、住所、口座、給与、取引先など、さらに重い物ばかりです。アプリのサーバーの管理者 ID があれば、全部のデータを読めます。人や部署ごとに見える範囲を分けているのは、画面の側だけです。データベースの側では、分かれていません。

### クラウド: 運営する側も、客の中も、1 つで全部に届く

クラウドも、客どうしは分けています。でも、運営する側の署名の鍵や、ホストを管理する部品は、全部の客に共通です。私は、ここが分かれていない所だと見ています。

2023 年には、22 の組織と 503 の個人アカウントのメールに、攻撃者が入りました（`22 enterprise organizations, as well as 503 related personal accounts`）。攻撃者は Microsoft の署名の鍵で、サインイン用のトークン（札）を偽造しました。この札は、客がどう設定していても通りました[^8]。米国のサイバー安全審査会（CSRB）は 2024 年 3 月の報告で、この侵入は防げた（`this intrusion was preventable and should never have occurred`）と記しています[^8]。

昨日（2026 年 12 月 14 日）も、Azure の仮想マシンとデータベースが、複数のリージョンで使えなくなりました。日本時間の 2 時 20 分ごろから 13 時 30 分ごろまでです。ホストを管理する部品（Host Agent）が止まったか、起動しなかったためで、メモリ破損の兆しがありました。どの変更が原因かは、まだ調べています（追跡 ID: `YG6T-SK8`）[^9]。

客の中も、分かれていません。特に Entra ID がひどいと、私は見ています。Microsoft は、Entra ID の全体管理者（Global Administrator）はほぼ制限の無い力を持つため 5 人より少なくする様に勧めています（`Global Administrators essentially have unrestricted access`）[^10]。これは Microsoft だけではありません。AWS のルートユーザーはアカウントの全サービスと資源にすべての権限を持ち（`complete access to all AWS services and resources in the account`）[^11]、Google Workspace の特権管理者も組織アカウントの全部を管理できます（`can manage every aspect of your organization's account`）[^12]。しかもクラウドでは、その入り口がインターネットにあります。脆弱性が無ければ大丈夫ですが、1 つあれば全部の権限を奪われます。私は、ここがクラウドの一番の問題だと見ています。

実際に、その脆弱性がありました。2025 年 9 月に公表された Entra ID の脆弱性（CVE-2025-55241）には、Microsoft 自身が一番重い 10.0 の深刻度を付けています[^13]。見つけた研究者は、この脆弱性で世界中の Entra ID のテナントを乗っ取れた、と書いています（`This vulnerability could have allowed me to compromise every Entra ID tenant in the world`）。使われたトークンは、出された時にも、使われた時にも、記録が残らない作りでした。報告から数日で、Microsoft が直しています[^14]。

鍵が 1 つ盗まれただけで入られ、管理部品が 1 つ壊れただけで複数のリージョンが止まりました。脆弱性が 1 つあれば、世界中の会社の全体管理者権限まで届く所でした。攻撃でもそうでなくても、止まる事そのものが問題だと私は見ています。しかも、客はその中を確かめられず、Mythos に読ませる事も出来ません。

## なぜ今まで、分けて守れなかったのか

WordPress も、VBA も、基幹システムも、本来はサンドボックスなどで分けて守るべきでした。クラウドも、脆弱性が 1 つあれば全部の権限を奪われる作りのままです。

それでも今まで、この作りのままで済んでいた理由は、**コスト**にあると私は考えています。人が手作業で分離の仕組みを作るにはコストが掛かりすぎ、守る側には作れませんでした。一方で攻める側も、脆弱性を探して悪用するには費用と手間が掛かりすぎたため、脆弱性はあっても多くは見つからないままでした。

両側ともコストが高かったからこそ、分けていない作りのままで、なんとか回っていたのです。

## AI が優秀になりすぎた ── 攻める側も、守る側も変わった

AI の登場で、そのコストが攻める側と守る側の両方で下がりました。

**攻める側**の変化は、すでに事実として報告されています。Anthropic は 2025 年 11 月 13 日、AI を使ったサイバー攻撃を阻止した報告の中で、「高度なサイバー攻撃を行う壁は大きく下がった。これからも下がり続ける」（`The barriers to performing sophisticated cyberattacks have dropped substantially—and we predict that they'll continue to do so.`）と述べました[^15]。この攻撃では AI が作業の **80〜90%** を担い、「人のチームならとても長い時間が掛かる量だった」（`The sheer amount of work performed by the AI would have taken vast amounts of time for a human team.`）と報告されています[^15]。

AI は、脆弱性を見つける事でも優秀になりすぎました。Anthropic と約 50 の協力先は、Mythos の試験版で重いか深刻な脆弱性を **1 万件以上**見つけています[^16]。Anthropic は、以前は新しい脆弱性をどれだけ速く見つけられるかが守りの進み方を決めていたが、今は確かめて、知らせて、直す速さが決める、と書いています（`Progress on software security used to be limited by how quickly we could find new vulnerabilities. Now it's limited by how quickly we can verify, disclose, and patch the large numbers of vulnerabilities found by AI.`）[^16]。

脆弱性を見つけるのが難しかったからこそ、1 つの脆弱性で全部を奪われる作りでも持っていました。クラウドも同じです。AI が脆弱性を安く見つける様になった今、この作りはもう持たないと、私は見ています。

一方で、**守る側**も AI で作れる様になりました。私が一人と AI で開発している `aiseed office` では、Linux 上でコードをサンドボックスの中で動かしています[^17]。ネットワークは使えず、ホームフォルダーも見えない作りです[^17]。

分けて作る事は、もう一人でも出来ます。

## 分けたつもりでも、分かれていない ── Mythos で見つかった実例

ただし、ここで一番大事な問題が出てきます。**AI で分けて作ったつもりでも、確かめなければ本当には分かれていません。**

実際に Claude Mythos で検査して分かった例を挙げます。なお、まだ直していない脆弱性の中身は、公開の場のため書きません。

### aiseed office（2026 年 12 月 11 日）: 分けたはずの仕組みがつながっていた

`aiseed office` は、表計算と文書のアプリを AI で作り直しているソフトウェアです[^17]。人から届いた Excel や Word のファイルを手元で開いて使えます。

2026 年 12 月 11 日に、全体を安全の面から読む様に Mythos へ頼んだ所、朝 8 時半に報告が上がりました。重い問題が 5 件、中くらいが 12 件、軽い問題が 3 件です[^17]。

その中で、分けたつもりだった箇所から次の 2 つが見つかりました。

- **開く事と動かす事を分けたつもりだったのに**: 受け取ったフォルダーを開くだけで、中の Python が動いてしまう場面がありました。
- **サンドボックスも外とのつながりが切れていなかった**: Linux のサンドボックス内から、鍵を持つ仕組みや環境変数に届いてしまう箇所が見つかりました[^17]。その日のうちに、外とのつながりをすべて切る形へ直しました[^17]。

報告の中には、仕様の判断が要る修正が 4 件ありました（たとえば「フォルダーは利用者が信用すると決めるまで Python を動かさない」）。この時、守りの順番も決めました。1 番目は、利用者が信用したフォルダーだけ動かす事です。サンドボックスは 2 番目で、サンドボックスだけには頼りません[^17]。

判断の要らない直し 9 件と、決めた 4 件を合わせた 13 件を、Mythos がその日のうちに直しました（午後 4 時前、報告から 7 時間ほど）。次の版（`app-v0.1.0-alpha.8`）で公開し、その後、運用側が「ホーム画面の全項目を押す試験」と「114 画面を比べる試験」を追加しています[^17]。作るのも AI、確かめるのも AI、直すのもその日のうちでした。

### 畑の記録アプリ seed（2026 年 11 月 26 日の夜）: 確かめた人も、間違えていた

分けたつもりでも抜けるのは、コードだけではありません。確かめる側も間違えます。

`seed` は、Claude のハッカソン（Built with Claude: Japan 2026）で作った畑の記録アプリです[^3][^18]。写真を撮って一言話すと記録になり、認証と記録を持つ小さなサーバーが 2 つあります。

Mythos に渡す前に 3 回の検査を行い、直していました[^3]。ところが、Mythos に以前の結果を見せずにコードと修正内容そのものを読ませ、PC の中にサーバーを立てて細工したリクエストも送ってみました。すると、新しく 13 件が見つかりました[^3]。その中に、次の問題が含まれていました[^3]。

- **以前の修正の抜けが 2 件。そのうちの 1 件は、検査担当が「確かめた」と記録していた箇所だった。**
- **直すために足したコードが、別の箇所を壊していた不具合が 2 件。**

直せる箇所を直し、Fable と Mythos の 2 つが別々に確かめ直しました[^3]（設計変更を伴う 4 件は未修正です）。この時の記録（ブログ 057）には、「確かめた人の後に、もう 1 つ別の目を置く。同じ目は、同じ所を見落とす。」と残しました[^3]。

さらに、私たちの組織（aiseed.dev）の仕組みを検査した際にも、バックアップを確かめる道具が、中身が空でも「全部合っています」と返してしまう不具合が見つかりました。コードは直しましたが、直した道具は、まだバックアップの機械では動かしていません。確かめる人も、確かめる道具も間違えます。

だから私は、Microsoft も勧めているゼロトラストの原則（「決して信用せず、常に確かめる」`never trust, always verify`）[^19]を自分の開発にもそのまま当てはめ、**「誰も信じない。毎回、テストで確かめる」**という形を採っています。

## 今の検査の形

11 月に `seed` を検査した時は、「直す担当」と「読むだけの検査担当」の 2 つのセッションに分けていました。

12 月 14 日に、このやり方を変えました。今の形は次の 3 点です。

- **読むだけの検査担当は置かない。** Mythos に直接検査させます。
- **Mythos に改善案まで出させる。** 問題によっては、直すコードまで書かせます。
- **そのコードのテストは、運用側で行う。**

```mermaid
flowchart TB
  T["対象<br/>コード・設定・設計書"]
  M["Mythos が直接検査<br/>同じ形式で報告し、確かめていない範囲も書く<br/>改善案・問題によってはコードまで書く"]
  D["仕様の判断が要る直し<br/>人と AI で話し合って決める"]
  U["運用側がテストで確かめる<br/>（書いた側とは別の側）"]

  T --> M --> D --> U
  U -->|直したら、もう一度 Mythos に読ませる| M

  classDef step fill:#e8f5e9,stroke:#7a9a6d,color:#3a4d34
  class T,M,D,U step
```

コードは、人が書いても、AI が書いても、Mythos が書いてもよいと私は考えています。誰が書いても間違えるからです。以前の形と比べて、分ける事自体は変わっていません。変わったのはどこで分けるかであり、前の「直す人／確かめる人」から、今は**「書く側／テストする側」**を分けます。先に挙げた `aiseed office`（12 月 11 日）は、すでにこの形でした。

やり方を変えても、次の 5 つの決まりは変えていません。

1. **偽の値だけを使い、手元の PC の中だけで試す**: 動かして確かめる時は、PC の中にサーバーを立てて細工したリクエストを送るなど、偽の値とローカル環境だけに限定します。
2. **鍵と利用者のデータは渡さない**。
3. **見つけた内容は 1 件ずつ同じ形式で書かせる**: **何が、どこで、どう確かめたか、どの位重いか、直し方の案**の 5 項目です。
4. **確かめていない範囲も書かせる**。
5. **仕様の判断が要る修正は、AI と話し合って決める**: 人は「今どう使っているか」「何が出来ないか」を伝え、AI は「なぜそう直すのか」を説明します。お互いに理解した上で一緒に決めるのが良いと、私は考えています。

なお、別のモデルの併用や、自動化・CI への組み込みなども検討しています。今の形に固定せず、これからも変えていく考えです。

## AI なら、必要な機能だけの Office も作れる ── aiseed office

ここで、先ほど取り上げた `aiseed office` を紹介します。無料のオープンソース（ライセンスは `AGPL-3.0-or-later`）で、コードと配布物を GitHub で公開しています[^17]（アプリ名は「aiseed office」ですが、リポジトリ名はまだ `officework` で、次の版で揃える予定です）。2026 年 12 月 14 日に公開した `app-v0.1.0-alpha.11` では、古い `.xls` や `.doc` も開ける様になりました[^20]。

README に掲げている方針は次の 2 点です[^17]。

- 機密を外に出さない。ファイルは手元に置き、つなぐ AI は自分で選べる。日々の運用は、AI 無しでコードだけで回る。
- Debian で動かす。Windows を消し、Windows でしか動かない物は仮想環境の中に置く。

一人と AI で、Word と Excel のファイルを開いて編集し、保存できる Office を作っています。出力結果を PDF にして Word や Excel と行単位で比較しており（官公庁や自治体の様式 `.xlsx` 55 枚）、114 の画面を撮影して差分を見る試験も備えています[^17]。

私は、MS Office のかわりになる物を一人と AI で作れる事自体が大きいと考えています。MS Office より上である必要はありません。必要な機能だけあれば足ります。

しかも新しく作るため、最初から分けて設計できます。

1. **開いただけでコードが動く仕組みが無い**: 先に書いた通り、`aiseed office` には VBA に当たる物が無く、`.xlsm` などの VBA は動かしません[^17]。文書とプログラムを、最初から分けています。
2. **コードを誰でも確かめられる**: AGPL-3.0 で公開しているため、誰でも Mythos に読ませて確かめられます。
3. **見つかった脆弱性を、その日のうちに直せる**: 12 月 11 日の例では、Mythos の報告から 7 時間ほどで 13 件の修正を入れました。

一方で、結果を実際より良く見せないために、今の限りも 4 つ書いておきます。

- まだ alpha 版です。
- Windows と Mac 上での動作は確かめていません。Windows と Mac にはマクロのサンドボックスがまだありません。
- 12 月 11 日の検査はコードを読む形であり、攻撃の再現はしていません。利用している部品の脆弱性照合も行っていません[^17]。
- 使う人がまだ少ないため、攻撃されて試された数も少ない状態です。

## 始め方 ── CVP の条件と 4 つの手順

これからの時代は、Mythos でチェックする事が重要です。まずは今ある自分のコードや設定を、Mythos で検査する事から始めるのが最も実践的だと私は考えています。

Claude Fable と Claude Mythos は同じ元のモデルであり、Mythos 5.2 は Fable 5.2 からサイバーと生物の安全策の一部を外した形です[^21]。利用するには、Anthropic の Cyber Verification Program（CVP）の審査を通る必要があります[^21][^22]。

CVP の主な条件は次の通りです（2026 年 12 月 14 日に公式ページ[^22]で確認した内容です。条件は変わるため、申し込む前に必ず公式ページをご確認ください）。

| 項目 | 内容 |
|---|---|
| 3 つの枠 | **守りの枠**（Defense Access）、**レッドチームの枠**（Red Team Access）、**特別な枠**（Specialized Access）。どの枠にも Mythos が含まれます |
| 個人での申請 | 独立の研究者、オープンソースの保守担当者、バグ報奨金で脆弱性を探す人などの個人は、**守りの枠のみ**申請できます（`Individuals, such as independent researchers, open-source maintainers, and bug bounty hunters, can apply for Defense Access.`）。レッドチームの枠は組織のみです |
| 使える仕事の範囲 | 自組織のコードや仕組みを守る仕事は、どの枠でも行えます。顧客のシステムや顧客が使う製品の検査には、参加後に別途承認が必要です（`External use: Security work for your customers, or a product they use. This needs a separate approval`） |
| 対象プラン | Free プランでは使えません。Pro、Max、Ultra、Team、Enterprise、および API で利用できます |
| 本人確認と審査の目安 | 政府発行の身分証と顔写真で本人確認を行います（組織の場合は組織確認も必要）。審査の目安は守りの枠で 2 日、通らなかった場合は 7 日後に再申請できます |
| **今日（12 月 15 日）からの変更** | 守りの枠ではフィッシングに強い多要素認証が必須になり、**API キーは使えなくなって Workload Identity Federation へ移行**します。以前から参加している人も新しい条件への移行が必要です |
| その他の決まり | 全員にデータ保持が求められます。CVP で変わるのはサイバーの安全策だけで、利用規約（Usage Policy）はすべて有効です。DoS 攻撃など、どの枠でも禁止されている行為があります |

私の経験では 2026 年 11 月に申し込んだ際、承認まで 30 分も掛かりませんでしたが、公式の目安は 2 日ですので、30 分を当てにしない様にしてください。

また、**自分のサイトの WordPress のプラグインを確かめるのは、どの枠でも出来ます**。自分の組織を守る仕事だからです。顧客のサイトや、顧客が使う製品を確かめるには、別の承認が要ります[^22]。

始める手順は、次の 4 つです。Mythos には、作ったコードだけでなく、動いている設定も、これから作る設計書も読ませられます。

1. **CVP の公式ページを読んで、守りの枠（Defense Access）に申し込む**[^22]
2. **自分のコードか設定を、1 つ選ぶ**
3. **「今の検査の形」の 5 つの決まりで、Mythos に直接検査させる**
   直し方まで、問題によっては直すコードまで書かせます。
4. **書かせたコードは、運用側がテストする**
   直したら、もう一度 Mythos にも読ませます。

古いシステムであっても、前と同じ答えが出るかを確かめながら AI と作り直せると、私は考えています。

## 先に、反論に答えます

ここまでの内容には、こう思う人もいるでしょう。先に 2 つの反論に答えておきます。

### Mythos が書いたコードを、Mythos が確かめたら、自分の答えを自分で採点するのと同じでは

だからこそ、テストは運用側で行います。「今の検査の形」に書いた通り、書いた側と確かめる側を分ける事は変わっていません。

### Mythos も見落とすのでは

見落とします。見つかるのは、見た範囲の問題だけです。だからこそ、確かめていない範囲も報告に書かせます。実際、`aiseed office` の報告には、Windows と Mac 上での動作を確かめていないと明記されていました[^17]。

## おわりに

AI が、脆弱性を見つけるのに優秀になりすぎました。1 つの脆弱性で全部に届く作りは、もう持ちません。

でも、同じ AI で、分けて作る事も、確かめる事も出来る様になりました。人が書いても、AI が書いても、間違いはあります。だから、分けて作り、Mythos で確かめ、書いた側とは別の側がテストします。

まずは手元のコードか設定を 1 つ選んで、Mythos で検査してみてください。

---

[^1]: 12 月 8 日の記事「Claude Code で作ったアプリを、運用しようとして、分かった事 ──『天才たちの国』の、外側の、6 つの課題」 https://qiita.com/yniji/items/3bce6f66aad50635aa89
[^2]: Patchstack「State of WordPress Security in 2026」 https://patchstack.com/whitepaper/state-of-wordpress-security-in-2026/
[^3]: aiseed.dev ブログ 057 https://aiseed.dev/blog/mythos-inspection-seed/
[^4]: NCSC New Zealand「Compromised Websites Serving ClickFix Pages」（2026 年 9 月 2 日） https://www.ncsc.govt.nz/alerts/compromised-websites-serving-clickfix-pages/
[^5]: aiseed.dev ブログ 054 https://aiseed.dev/blog/vba-cannot-be-fixed/
[^6]: Microsoft Learn「Declare statement (VBA)」 https://learn.microsoft.com/en-us/office/vba/language/reference/user-interface-help/declare-statement
[^7]: Microsoft Learn「Macros from the internet are blocked by default in Office」 https://learn.microsoft.com/en-us/microsoft-365-apps/security/internet-macros-blocked
[^8]: 米国サイバー安全審査会（CSRB）の報告（2024 年 3 月） https://www.cisa.gov/resources-tools/resources/CSRB-Review-Summer-2023-MEO-Intrusion
[^9]: Microsoft Azure 稼働状況の履歴（追跡 ID: YG6T-SK8） https://azure.status.microsoft/en-us/status/history/
[^10]: Microsoft Learn「Best practices for Microsoft Entra roles」 https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/best-practices
[^11]: AWS「AWS account root user」 https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html
[^12]: Google Workspace 管理者ヘルプ「Prebuilt administrator roles」 https://support.google.com/a/answer/2405986?hl=en
[^13]: NVD「CVE-2025-55241」（2025 年 9 月 4 日公表） https://nvd.nist.gov/vuln/detail/CVE-2025-55241
[^14]: Dirk-jan Mollema「One Token to rule them all - obtaining Global Admin in every Entra ID tenant via Actor tokens」 https://dirkjanm.io/obtaining-global-admin-in-every-entra-id-tenant-with-actor-tokens/
[^15]: Anthropic「Disrupting an AI-orchestrated cyber espionage campaign」（2025 年 11 月 13 日） https://www.anthropic.com/news/disrupting-AI-espionage
[^16]: Anthropic「Project Glasswing: An initial update」（2026 年 5 月 22 日） https://www.anthropic.com/research/glasswing-initial-update
[^17]: aiseed office（officework）のコードと安全記録（`docs/sekkei/anzen.ja.adoc`） https://github.com/aiseed-dev/officework
[^18]: seed のコード https://github.com/aiseed-dev/seed
[^19]: Microsoft Learn「Zero Trust Overview」 https://learn.microsoft.com/en-us/security/zero-trust/zero-trust-overview
[^20]: aiseed office `app-v0.1.0-alpha.11`（2026 年 12 月 14 日） https://github.com/aiseed-dev/officework/releases/tag/app-v0.1.0-alpha.11
[^21]: Anthropic「Introducing Claude Fable 5.2 and Claude Mythos 5.2」 https://www.anthropic.com/claude-fable-and-mythos-5-2
[^22]: Anthropic「Cyber Verification Program」 https://support.claude.com/en/articles/14604842
