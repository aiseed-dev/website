<!--
投稿先: Qiita(Claude Code Advent Calendar 2026、12 月 15 日の枠 https://qiita.com/advent-calendar/2026/claudecode)
題: AI が優秀になりすぎた ── 複雑にしない。Claude Mythos で強くする
タグ: ClaudeCode、Claude、Mythos、セキュリティ、AI駆動開発
状態: 下書き(2026-12-15 投稿予定)。2026-12-15 の朝に、動画の台本と同じ筋で、もう一度一から書き直した(Claude Fable 5.2)。Gemini が見て、5 つの指摘をした。2 と 5 は入れ、1 と 4 は一部を入れ、3 は入れていない。
前の題は「システムを AI で分けて作り、Claude Mythos で確かめる」。前の版は、git の履歴(e742d71)に在る。
筋の元になった本人の言葉(2026-12-15):
「防火壁のような手間のかかることはしない」「シンプルなもので数で勝負」
「Mythosを使って複雑にしない。Mythosを使って強くする。ここがポイント」
「脆弱性があったときに、それを守って複雑にしないこと」「殆んど使わない部分は切り捨てる」
「今のシステムは、例外処理と見た目を良くするために太りすぎ」
「一から作り直せよ」「何でもできるように複雑にするなということ」
「今回のように、Webを公開するだけで数台のPCが必要になることがおかしい」
「数台使っても、Webサーバーが攻撃でやられたら止まってしまう」
「一番大切なのは、出来ないことをやらない」
「完全をもとめると、どんどん重装備になっていって空母になっていっていた」
「空母がそうでしょう。護衛がたくさん必要になる。それでも、飽和攻撃されたら、抵抗できない」
「Fableが間違っているところでは」
「植物が種をたくさんつけるのと同じ」
「まず、守れるようにする。それでも問題が発生する部分は数を増やす」
「WordPressではなくて、Web。VBAでなくて、Office にするのがいいのでは」
「マッチングできないようにしておくのが重要です。クラウドの上の AIも攻撃者も同じことでしょう」「ここが一番のポイントですね」
「基幹システムもいれて」
下の本文を、そのまま Qiita に貼る。
-->

この記事は、Claude Code Advent Calendar 2026 の 15 日目の記事です。

**AI が、脆弱性を見つけるのに優秀になりすぎました。何でも出来る様に、大きく複雑にしたシステムは、もう守れません。守りを足して、さらに複雑にする事も、答えではありません。まず、個々のシステムを単純にして、守れる様にします。読まれても、誰の物かを割り出せない様にしておきます。それでも問題が起きる所は、数を増やします。Claude Mythos は、複雑にするためではなく、強くするために使います。**

今日、2026 年 12 月 15 日は、Mythos を使うための審査プログラム（Cyber Verification Program）の条件が変わる日です。記事の終わりに、始め方をまとめました。

## AI が優秀になりすぎた

Anthropic は 2025 年 11 月 13 日、AI を使ったサイバー攻撃を阻止した報告の中で、「高度なサイバー攻撃を行う壁は大きく下がった。これからも下がり続ける」（`The barriers to performing sophisticated cyberattacks have dropped substantially—and we predict that they'll continue to do so.`）と述べました[^1]。この攻撃では、AI が作業の **80〜90%** を担いました[^1]。

AI は、脆弱性を見つける事でも優秀になりすぎました。Anthropic と約 50 の協力先は、Mythos の試験版で、重いか深刻な脆弱性を **1 万件以上**見つけています[^2]。Anthropic は、以前は新しい脆弱性をどれだけ速く見つけられるかが守りの進み方を決めていたが、今は確かめて、知らせて、直す速さが決める、と書いています（`Progress on software security used to be limited by how quickly we could find new vulnerabilities. Now it's limited by how quickly we can verify, disclose, and patch the large numbers of vulnerabilities found by AI.`）[^2]。

OpenAI は、2026 年 12 月 11 日に出した新しいモデルの説明に、最近公表された Chrome の脆弱性を使ってブラウザーの中で好きなコードを動かす試験で、**90%** 成功したと書いています。前のモデルは 60% でした（`achieved arbitrary code execution in the Chrome renderer in 90 percent of attempts, compared with 60 percent for GPT-6.2 Astra`）[^3]。

今までは、脆弱性を見つけるのが難しかったので、脆弱性があっても、多くは見つからないままでした。今は、AI が安く見つけます。

## 何でも出来る様に作ったシステム

人が書いたコードにも、AI が書いたコードにも、間違いがあります。危ないのは、その 1 つの間違いが、全部に届く作りです。何でも出来る様に、1 つの物に機能と権限を足して来たシステムが、そうなっています。例を 4 つ挙げます。

### Web

全ての Web サイトの **37.6%** が、WordPress で作られています（2026 年 12 月）[^4]。WordPress は、プラグインを足せば、何でも出来ます。

2025 年に WordPress の周辺で新しく見つかった脆弱性は、**11,334 件**です（`11,334 new vulnerabilities were found in the WordPress ecosystem in 2025`）[^5]。その **91%** はプラグインで、本体は **6 件**、しかもどれも優先度の低い問題でした（`There were only 6 vulnerabilities reported in the WordPress core, but these were low priority issues.`）[^5]。

ところが WordPress では、データベースに入る ID とパスワードが、設定ファイルに書かれています。プラグインの脆弱性 1 つで、それを読めてしまいます[^6]。データベースには、サイト全体のデータが入っています[^6]。

### Office

Office の文書には、VBA のマクロを入れられます。マクロは、文書の中に入れたプログラムで、文書を開いた人の権限で動きます[^7]。Windows の DLL の関数も呼び出せます（`declare references to external procedures in a dynamic-link library (DLL)`）[^8]。文書が、何でも出来るプログラムを運びます。

Microsoft 自身も、VBA のマクロは、悪意のある人がマルウェアやランサムウェアを入れる、よくある経路だと説明しています（`VBA macros are a common way for malicious actors to gain access to deploy malware and ransomware.`）[^9]。

### 基幹システム

企業の基幹システム（ERP や、営業と顧客を管理する SFA、CRM など）も、同じ作りだと、私は見ています[^6]。会社の仕事を何でも載せられる様に、1 つの物に、機能とデータを足して来ました。入っているのは、住所、口座、給与、取引先などの、重いデータです。

アプリのサーバーの管理者 ID があれば、全部のデータを読めます。人や部署ごとに見える範囲を分けているのは、画面の側だけです。データベースの側では、分かれていません。アプリの脆弱性が 1 つあれば、会社の全部のデータに届きます。

### クラウド

Microsoft は、Entra ID の全体管理者（Global Administrator）は、ほぼ制限の無い力を持つので、5 人より少なくする様に勧めています（`Global Administrators essentially have unrestricted access`）[^10]。その入り口は、インターネットにあります。

2025 年 9 月に公表された Entra ID の脆弱性（CVE-2025-55241）には、Microsoft 自身が、一番重い 10.0 の深刻度を付けています[^11]。見つけた研究者は、この脆弱性で、世界中の Entra ID のテナントを乗っ取れた、と書いています（`This vulnerability could have allowed me to compromise every Entra ID tenant in the world`）[^12]。報告から数日で、Microsoft が直しています[^12]。

## 守りを足すと、さらに複雑になる

こういうシステムを、作りはそのままにして、防火壁、サンドボックス、権限の設定などの守りを、周りと中に足して守ろうとして来ました。私は、これが間違いだったと考えています。理由は 3 つです。

**1. 守りでは、止まらない所があります。** WordPress のプラグインの脆弱性は、サイトを見せるために開けてある口から届きます。防火壁では止まりません。Office も同じです。Microsoft は 2022 年から、インターネットから来たファイルのマクロを、既定で止めています[^9]。でも、これは入り口で止めているだけです。文書がプログラムを運ぶ作りは、変わっていません[^7]。

**2. 守りにも、間違いがあります。** 守りも、人や AI が書いたコードと設定だからです。私が一人と AI で作っている、表計算と文書のアプリ `aiseed office` で、2026 年 12 月 11 日に、全体を安全の面から読む様に、Mythos へ頼みました。重い問題が 5 件、中くらいが 12 件、軽い問題が 3 件、報告されました[^13]。その中に、Linux のサンドボックスが、外とのつながりを切れていなかった、という問題がありました[^13]。その日のうちに、すべて切る形へ直しました[^13]。

**3. 守りを足すほど、確かめる範囲が増えます。** 私は、Web のサイトを公開するだけの事に、守りのために、役目の違う数台の機械を使う形を、AI（Claude Fable）と作って来ました。危険を 1 つ見つけるたびに、Fable は守りを 1 つ足す事を勧め、私はそれを受け入れました。今は、これがおかしいと考えています。数台を使っても、Web のサーバーが攻撃でやられたら、サイトは止まります。

空母が、同じ作りです。空母は、守るために、多くの護衛の艦が要ります。それでも、安いミサイルやドローンで、数多く同時に攻められたら、守り切れません。空母 1 隻を失えば、そこに載せた力を全部失います。ドローン 100 機は、50 機を落とされても、残りの 50 機が働きます[^14]。

AI は、ソフトウェアを攻める側に、この「安く、数多く」を与えました。守りを足しても、その数には追い付けません。

## 複雑にしない。Mythos で強くする

同じ AI を、守る側も使えます。大事なのは、使い方です。**Mythos を使って、複雑にしません。Mythos を使って、強くします。**

### 一番大切な事: 出来ない事を、やらない

何でも出来る様に作った大きなシステムを、守りを足して守り切る事は、出来ません。完全に守ろうとすると、守りが増えて、システムはさらに大きく、複雑になります。

AI は、頼めば、守りをいくらでも足します。Fable と私が、そうなっていました。だから今は、AI に「複雑にするな」と伝えています。出来ない事は、やりません。

### まず、守れる様にする

- **何でも出来る様には、作らない。** 必要な機能だけを持つ、単純な物にします。今のシステムは、例外の場合の処理と、見た目を良くするための部分で、大きくなりすぎています。殆ど使わない部分は、切り捨てます。
- **継ぎ足さずに、一から作り直す。** 人が作っていた時は、物を 1 つ作るコストが高かったので、1 つの大きな物に機能を足して、皆で使って来ました。AI で作るコストが下がった今は、必要な機能だけの物を、一から作れます。
- **脆弱性が見つかったら、その物を直す。** 周りに守りを足して、複雑にする事は、しません。
- **AI を、それぞれの機械の上で動かす。** その機械のコードと設定を、その機械の上の AI が、直接読んで直します。守る物と、直す AI の間に、防火壁を置きません。

### 読まれても、突き合わせが出来ない様にしておく

ここが、一番のポイントです。

機械の上の AI は、その機械の鍵と利用者のデータも読めます。読んだ物は、クラウドの上のモデルに送られます。だから、1 つの機械に載せる役目とデータを、小さくします。そして、**そのデータだけでは、ほかのデータと突き合わせて、誰の物かを割り出せない様にしておきます。** 読むのが、クラウドの上の AI でも、攻撃者でも、同じ事です。

基幹システムは、この逆です。住所、口座、給与が、1 つのデータベースに在って、突き合わせが出来ます。

### それでも問題が起きる所は、数を増やす

守り切れない所には、守りを足しません。数を増やします。用途ごとに、別々の単純な物を作ります。1 つが破られても、失うのはその 1 つだけです。残りは、動き続けます。

植物が、種を数多く付けるのと同じです。多くが食べられても、残りが芽を出します。

### aiseed office の例

`aiseed office` は、表計算と文書のアプリを、AI で作り直している物です[^13]。AI なら、必要な機能だけのかわりを作れます。VBA に当たる物は、初めから持ちません。`.xlsm` などの VBA は動かしません[^13]。

12 月 11 日に Mythos が報告した問題は、判断の要らない直し 9 件と、人と決めた 4 件を合わせた 13 件を、Mythos がその日のうちに直しました（報告から 7 時間ほど）[^13]。見つかった所に守りを足したのではなく、その物を直しました。

この時、守りの順番も決めました。1 番目は、利用者が信用したフォルダーだけ動かす事です。サンドボックスは 2 番目で、サンドボックスだけには頼りません[^13]。

`aiseed office` は、まだ alpha 版です。Windows と Mac の上での動作は、確かめていません。Windows と Mac には、マクロのサンドボックスが、まだありません。12 月 11 日の検査は、コードを読む形です。攻撃の再現は、していません[^13]。

## 確かめる側も、間違える

畑の記録アプリ `seed`[^15] は、Mythos に渡す前に、3 回の検査をして、直していました[^6]。Mythos に、以前の結果を見せずに、コードと修正そのものを読ませると、新しく 13 件が見つかりました[^6]。その中に、前の直しの抜けが 2 件ありました。そのうちの 1 件は、検査担当が「確かめた」と記録していた所でした[^6]。

だから、検査も単純な形にしています（2026 年 12 月 14 日から）。

- 読むだけの検査担当は、置かない。Mythos に、直接検査させる。
- 改善案まで出させる。問題によっては、直すコードまで書かせる。
- そのコードのテストは、書いた側とは別の、運用側で行う。

攻撃を試す検査は、これとは別に行います。Mythos に渡すのは、偽の値だけです。試すのは、手元の PC の中に立てたサーバーだけです。本番の鍵と利用者のデータは、渡しません。Mythos も見落とすので、確かめていない範囲も、報告に書かせます。

## 始め方

Claude Fable と Claude Mythos は、同じ元のモデルです。Mythos 5.2 は、Fable 5.2 から、サイバーと生物の安全策の一部を外した形です[^16]。使うには、Anthropic の Cyber Verification Program（CVP）の審査を通る必要があります[^16][^17]。

次の条件は、2026 年 12 月 14 日に公式の頁[^17]で確かめた物です。条件は変わるので、申し込む前に、必ず公式の頁を見てください。

- 独立の研究者、オープンソースの保守担当者などの個人は、**守りの枠**（Defense Access）に申し込めます。
- 自分の組織のコードや仕組みを守る仕事は、どの枠でも出来ます。顧客のシステムや、顧客が使う製品の検査には、参加した後に、別の承認が要ります。
- Free プランでは使えません。
- 審査の目安は、守りの枠で 2 日です。
- **今日（12 月 15 日）から**、守りの枠では、フィッシングに強い多要素認証が必須になり、API キーは使えなくなります。Workload Identity Federation に移ります。以前から参加している人も、新しい条件に移る必要があります。

始める手順は、4 つです。

1. CVP の公式の頁を読んで、守りの枠に申し込む[^17]
2. 自分のコードか設定を、1 つ選ぶ
3. Mythos に直接検査させる。直し方まで、問題によっては直すコードまで書かせる
4. 書かせたコードは、運用側がテストする。直したら、もう一度 Mythos に読ませる

## おわりに

出来ない事は、やりません。何でも出来る様に、複雑にしません。まず、個々のシステムを単純にして、守れる様にします。読まれても、誰の物かを割り出せない様にしておきます。それでも問題が起きる所は、数を増やします。Mythos は、そのために使います。

まずは、手元のコードか設定を 1 つ選んで、Mythos で検査してみてください。

---

[^1]: Anthropic「Disrupting an AI-orchestrated cyber espionage campaign」（2025 年 11 月 13 日） https://www.anthropic.com/news/disrupting-AI-espionage
[^2]: Anthropic「Project Glasswing: An initial update」（2026 年 5 月 22 日） https://www.anthropic.com/research/glasswing-initial-update
[^3]: OpenAI「GPT-6.3 Astra System Card」（2026 年 12 月 11 日） https://deploymentsafety.openai.com/gpt-6-3-astra
[^4]: W3Techs「Usage statistics and market share of WordPress」（2026 年 12 月に確かめた。`WordPress is used by 57.2% of all the websites whose content management system we know. This is 37.6% of all websites.`） https://w3techs.com/technologies/details/cm-wordpress
[^5]: Patchstack「State of WordPress Security in 2026」 https://patchstack.com/whitepaper/state-of-wordpress-security-in-2026/
[^6]: aiseed.dev ブログ 057 https://aiseed.dev/blog/mythos-inspection-seed/
[^7]: aiseed.dev ブログ 054 https://aiseed.dev/blog/vba-cannot-be-fixed/
[^8]: Microsoft Learn「Declare statement (VBA)」 https://learn.microsoft.com/en-us/office/vba/language/reference/user-interface-help/declare-statement
[^9]: Microsoft Learn「Macros from the internet are blocked by default in Office」 https://learn.microsoft.com/en-us/microsoft-365-apps/security/internet-macros-blocked
[^10]: Microsoft Learn「Best practices for Microsoft Entra roles」 https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/best-practices
[^11]: NVD「CVE-2025-55241」（2025 年 9 月 4 日公表） https://nvd.nist.gov/vuln/detail/CVE-2025-55241
[^12]: Dirk-jan Mollema「One Token to rule them all - obtaining Global Admin in every Entra ID tenant via Actor tokens」 https://dirkjanm.io/obtaining-global-admin-in-every-entra-id-tenant-with-actor-tokens/
[^13]: aiseed office（リポジトリ名は `officework`）のコードと安全記録（`docs/sekkei/anzen.ja.adoc`） https://github.com/aiseed-dev/officework
[^14]: aiseed.dev「ドローン＋AIと中堅国防衛」 https://aiseed.dev/insights/drone-defense/
[^15]: seed のコード https://github.com/aiseed-dev/seed
[^16]: Anthropic「Introducing Claude Fable 5.2 and Claude Mythos 5.2」 https://www.anthropic.com/claude-fable-and-mythos-5-2
[^17]: Anthropic「Cyber Verification Program」 https://support.claude.com/en/articles/14604842
