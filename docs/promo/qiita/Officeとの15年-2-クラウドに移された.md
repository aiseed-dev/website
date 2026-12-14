<!--
投稿先: Qiita(Qiita 15 周年記念カレンダー)
題: Microsoft Office との 15 年(2/4) データは、クラウドに、移されました
タグ: Qiita15th、Excel、Microsoft365、クラウド、Office
状態: 投稿の状態は、README.md を見る
下の本文を、そのまま Qiita に貼る。【n 回目の URL】は、投稿した回の URL で埋める。
-->

この記事は、Qiita 15 周年記念カレンダーの記事です。4 回のシリーズ「Microsoft Office との 15 年」の、2 回目です。

1. Excel に Python が入るのを、待ちました(【1 回目の URL】)
2. データは、クラウドに、移されました(この記事)
3. 移した先では、Copilot が、全部を、読みます(【3 回目の URL】)
4. Office も、時代によって、変わるべきです。無ければ、AI で作ります(【4 回目の URL】)

## 当時: Office は、自分のパソコンの中の、アプリでした

2011 年の Office は、買って、自分のパソコンに入れる、アプリでした。ファイルも、自分のパソコンに、在りました。インターネットに繋がなくても、仕事が、出来ました。

同じ年の 6 月に、Microsoft は、クラウドのサービスの Office 365 を、始めました(https://news.microsoft.com/source/2011/06/28/microsoft-launches-office-365-globally/ )。それから、15 年です。

## 今: Microsoft の CEO の言葉

なぜ、こうなるのでしょうか。Microsoft の CEO の、サティア・ナデラは、2026 年 11 月に、ニューヨーク・タイムズの催しで、こう話しました。

- ふつうの事務の仕事には、今の AI で、ほぼ、足りている。
- Office の競争は、アプリの競争ではない。Office の下にあるデータが、クラウドに移った事だ。
- AI が何をするかの責任は、今は、AI を入れた側にある。

話した事を、短くまとめた物です。

ここが、一番おかしい所です。ナデラは、Office の下にあるデータが、クラウドに移った、と言いました。

データは、自分で移ったのでは、ありません。移させているのは、ナデラの Microsoft です。

やり方は、2 つです。強制する事と、自分のパソコンで使う方を、使いにくくする事です。

### まず、強制している事です。

- Excel の Python は、Microsoft のクラウドの上でしか、動きません。有料の契約が、要ります。買い切りの Excel では、使えません。
- Windows 11 の初めの設定には、Microsoft のアカウントと、インターネットの接続が、要ります。
- 会社向けの、有料の Copilot が、自動で使うのは、Microsoft 365 の中にあるデータです。AI を使いたければ、データを、Microsoft の中に、置く事になります。

### 次に、使いにくくしている事です。これが、一番の問題です。

- Word は、新しい文書を、初めから、クラウドに保存する様に、変わり始めました。
- Windows のメールのアプリは、2024 年の終わりに、使えなくなりました。代わりの、新しい Outlook は、Gmail のメールの写しも、Microsoft のクラウドに、置きます。
- OneDrive は、デスクトップと、書類のフォルダーを、初めから、クラウドに写す設定になっている、と報じられています。

切るには、利用者が、自分で、設定を探して、変えないといけません。何もしない人のデータは、Microsoft のクラウドに、入ります。選んだのは、利用者では、ありません。Microsoft です。

ナデラは、利用者の文脈と記憶を持つ事が、Microsoft の値打ちだ、と話しています。

Microsoft 365 の、会社向けのクラウドの売上は、2026 年 7 月から 9 月に、前の年より 17 パーセント、増えました。利益のためです。

Microsoft にとって、競争は、Excel を良くする事では、なかったのです。

## 今: VBA の穴は、残したままです

データは、クラウドに、移させました。けれども、自分のパソコンの Office の穴は、残したままです。

時代が、変わりました。攻撃に、AI が、使われます。

VBA のマクロは、ファイルを開いただけで、動きます。メールで届いた請求書の Excel のファイルを開いたら、ウイルスが動いていた、という事故が、今も、起きます。

止める設定は、あります。けれども、VBA を使う時は、動く設定に、変えます。使い終わるたびに、設定を戻している人が、どれだけ、いるでしょうか。

VBA は、Office 97 から、ほとんど、変わっていません。15 年の間に、Microsoft が力を入れたのは、データを、クラウドに移す事でした。手元の Office を、安全にする事では、ありませんでした。

## 今: 2026 年の秋の、Microsoft

データを移させた先の Microsoft で、この秋に起きた事です。

- 10 月の更新で、Microsoft が直した、製品の穴は、1474 件でした。初めて、1000 件を超えました。
- 10 月 26 日。Microsoft は、約 6 万人の従業員に、退職の申し出を、出しました。全部の従業員の、約 4 分の 1 です。
- 11 月 10 日の更新では、1094 件でした。2 か月続けて、1000 件を超えました。
- 11 月 12 日。Outlook のメールが、約 24 時間、止まりました。原因は、Microsoft が、7 月に、自分のサーバーに入れた変更に、隠れていた不具合でした。
- 11 月 18 日。ナデラは、こう話しました。これからは、修正を、試す間もなく、すぐに当てる。それが、不安定さを生む。

11 月の下旬。Microsoft が、社内に、コードレッドを出した、と、Reuters が、報じました。一番上の、緊急の合図です。

Microsoft 365 の責任者は、社内のメモに、こう書きました。Outlook のメールを動かす、Exchange Online の歴史で、利用者への影響が、一番、大きい障害だ。

Microsoft 365 は、99.9 パーセント、動く、と約束しています。止まって良いのは、1 年に、9 時間ほどです。24 時間は、ほぼ 3 年分です。

目標は、急ぎの修正を、1 時間で、世界中に、届ける事です。

同じ責任者のメモに、こう、あります。最近の、別の障害では、急ぎの修正が、世界中に届くまで、5 日から 6 日、掛かった。

穴だらけの物を、売って来たのです。

穴は、1 か月に、1000 件を超えます。ナデラの答えは、6 万人への、退職の申し出でした。希望して辞める人を、募る申し出です。Windows を作る部門も、対象に入っています。セキュリティの部門は、対象から、外れています。

それで、本当に、Windows と Microsoft 365 を、守れるのでしょうか。

ナデラは、同じ対談で、自分の仕事は、Microsoft が、社会から、仕事を許される様にする事だ、と言いました。

しかし、AI がする事の責任は、使う側に置いています。社会的な責任を、全く、果たしていません。

Microsoft の製品のソースコードは、公開されていません。使う側は、中を、自分で検査できません。サイバー攻撃への対策の、邪魔ばかりしています。

聞き手は、ナデラが CEO になってから、Microsoft の株価が、約 14 倍になった、と紹介しました。自社の株価の事しか、考えていない。私たちには、そう見えます。

待った者には、本当に、腹が立つ話です。

### 12 月 8 日: 社長は、政府に、AI の規制を求めました

Microsoft の社長のブラッド・スミスは、会社のブログに「AI の安全は、待てない」という記事を出しました。同じ日に、同じ題の 65 頁の白書も出しました。米国の議会に AI の安全の法律を求めて、政府に、最先端の AI モデルの公開を止める権限を求めています。

記事にも白書にも、Copilot、Microsoft 365、Windows の名前は、1 度も出ません。自分の製品について約束しているのは、脆弱性を見つけて直す力に投資を続ける、の 1 項目です。件数も、期限も、在りません。

穴は、1 か月に 1000 件を超えました。メールは、24 時間止まりました。その会社が、自分の製品の名前を書かずに、政府に規制を求めています。順番が逆です。法律は、早くても 2027 年です。自分の製品を直す事は、今日から出来ます。

### 同じ 12 月 8 日: 攻撃されている穴は、自分のブログに書いていません

同じ日に、Microsoft は .NET Framework の上の ASP.NET の脆弱性を直す更新を出しました。番号は CVE-2026-142748 です。セキュリティの会社は「NemesIIS」と呼んでいます。危険度は 10 点のうち 9.8 点です。認証なしで、外から、サーバーの上でコードを動かされます。

次の日に、Microsoft は「攻撃が観測された確かな証拠が在る」と書き足しました。米国の政府機関の CISA も、同じ日に「悪用が知られている脆弱性」の一覧に入れました。直す期限は 12 月 12 日です。

Microsoft がこれを書いたのは、脆弱性のデータベースの頁です。番号を知っていて、探しに行った人だけが読めます。12 月 12 日に確かめた時は、こうでした。

- ASP.NET の製品の頁には、この件は在りません。
- .NET の公式ブログの 12 月の更新の記事は、26 件の脆弱性を表に並べています。この番号は入っていません。.NET Framework の節は「リリースノートを見てください」の 1 文です。読んだ人が、この件が抜けていると、コメントに書いています。
- Microsoft のセキュリティのブログに在るのは、12 月 10 日の臨時の更新(CVE-2026-105519)の記事です。この件は、終わりの「詳しい情報」に、リンクが 1 つ在るだけです。

名前を付けて、仕組みを解説して、侵入の跡の探し方を書いているのは、セキュリティの会社と EU の機関です。

ナデラは 2024 年 5 月に、社員にこう書きました。セキュリティとほかの優先事項がぶつかったら、答えははっきりしている。セキュリティをやれ。

攻撃されている穴を、使っている人に届く所に書く事に、法律は要りません。

### 12 月 10 日: 3 日の間に 2 回、サーバーを止めます

2 日後の 12 月 10 日に、Microsoft は臨時の更新をもう 1 つ出しました。IIS の別の穴(CVE-2026-105519)です。危険度は 8.1 点です。これも、もう攻撃されています。

どちらの更新も、入れた後に再起動が要ります。Microsoft は、再起動が終わるまでは守られない、と書いています。まだ入れていない人は、臨時の更新 1 つで両方が直ります。早く入れた人ほど、3 日の間に 2 回、サーバーを止める事になります。

Windows Server の更新と再起動には、時間が掛かります。その間、その上のシステムは使えません。止められる夜や週末を待てば、その間は穴が開いたままです。

なぜ、Web サーバーの穴を直すのに OS ごと止めるのでしょうか。IIS が Windows に組み込まれているからです。

- 通信を受ける部品(HTTP.sys)は、Windows のカーネルの中で動くドライバーです。
- .NET Framework は、Windows の部品です。Microsoft がそう決めています。更新は、Windows の更新として出ます。

Linux で広く使われている nginx は、OS の上で動く普通のプログラムです。動かしたまま新しい版に入れ替える手順が在ります。

Microsoft も、新しい製品では分けました。新しい .NET は、Windows の版に縛られません。その Web サーバーの Kestrel は、IIS も HTTP.sys も要りません。OS とは別に直されます。今回の 9.8 点の穴も、新しい方は影響を受けません。

OS から外す事は出来ました。新しい製品で、もうやっています。本来は、IIS も OS から外す改修をするべきでした。古い方は、組み込んだまま残しました。直せたのに、直しませんでした。攻撃されているのは、その古い方で動いているシステムです。

知らせ方の話も、ここに繋がります。大きく知らせれば、「今すぐサーバーを止めて、再起動してください」と言う事になります。3 日の間に 2 回です。再起動に時間が掛かる作りのままでは、Microsoft は大きく知らせる事が出来ません。私たちには、そう見えます。

### Windows も Edge も、大きくなりすぎています

IIS だけの話では、ありません。Windows も Edge も、同じ作りです。古い物を外さずに、新しい物を足します。

- **古い物を、中に抱えています。** Edge は、Internet Explorer 11 の中身(MSHTML)を「IE モード」として持っています。2025 年 8 月に、攻撃者がこの IE モードを使いました。突いたのは、まだ直っていない穴です。Microsoft は 10 月に、IE モードを開くボタンを消しました。中身は残っています。
- **ほかのアプリが、Edge の部品に寄り掛かっています。** 新しい Outlook は、WebView2 の上に作られています。WebView2 は、Edge を表示の部品として使います。この部品は、Office を入れたパソコンに自動で入ります。
- **変えたのは、法律が在る所だけです。** ヨーロッパでは、Windows の検索やウィジェットのリンクが、選んだブラウザーで開く様になりました。Edge を消した後に、入れ直せと言われる事も無くなりました。Microsoft が書いている対象は、ヨーロッパ(欧州経済領域)です。デジタル市場法が在るからです。

外さずに足すので、大きくなる一方です。直した穴が 2 か月続けて 1000 件を超えたのは、その結果です。穴も、直す物も、再起動も増えます。

Office も同じです。VBA の穴は残したままで、Copilot と、クラウドでしか動かない Python を足しました。この記事の前の方に書いた通りです。

社長の記事の中身と、Microsoft 365 Copilot の事は、3 回目に書きます。

## AI を使えば、自分で作れます

でも、AI を使えば、自分で作れる時代になりました。

- 事務の仕事には、今の AI で、足りている。それなら、アプリは、自分で作れます。
- Office の競争は、データだ。それなら、データは、自分の所に、置けます。
- 責任は、AI を入れた側にある。責任を持つのなら、中が見える物の方が、良いです。

もう、ナデラの Microsoft は、必要ありません。

## 変わった事と、変わらない事

- **変わらない事**: 事務の仕事に、表と、文書が、要る事。VBA のマクロの穴が、残っている事。
- **変わった事**: データの置き場が、自分のパソコンから、Microsoft のクラウドに、移された事。

次の回では、移した先で、Microsoft 365 Copilot が何をしているかを、書きます。

## この記事の数字と事実の、元(2026 年 12 月 12 日までに、確かめた物)

- Microsoft の CEO の対談: The New York Times DealBook Summit 2026(2026 年 11 月 18 日) https://www.youtube.com/watch?v=MsZmV9wzEZ8 。話した事を、短くまとめています。
- Python in Excel: https://support.microsoft.com/en-us/office/data-security-and-python-in-excel-33cc88a4-4a87-485e-9ff9-f35958278327
- マクロを、初めから止める設定: https://learn.microsoft.com/en-us/microsoft-365-apps/security/internet-macros-blocked
- Windows 11 の仕様: https://www.microsoft.com/en-us/windows/windows-11-specifications
- Microsoft 365 Copilot: https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-overview
- Word の新しい文書の保存先: https://techcommunity.microsoft.com/blog/microsoft365insiderblog/save-new-files-automatically-to-the-cloud-in-word-for-windows/4445216
- 新しい Outlook: https://support.microsoft.com/en-us/outlook/getstarted/sync-your-account-in-outlook-to-the-microsoft-cloud
- OneDrive のフォルダーのバックアップ(報道): https://www.androidheadlines.com/2026/01/why-windows-11-enables-onedrive-backup-by-default-and-how-to-turn-it-off.html
- Microsoft の決算(2026 年 10 月 28 日): https://www.microsoft.com/en-us/Investor/earnings/FY-2027-Q1/press-release-webcast
- 直した穴の数(10 月 1,474 件、11 月 1,094 件): 窓の杜 https://forest.watch.impress.co.jp/docs/news/2155377.html
- 退職の申し出(約 6 万人): https://thenextweb.com/news/microsoft-buyouts-60000-employees-voluntary-exit-offer
- Outlook の障害: https://office365itpros.com/2026/11/16/exchange-online-outage-nov26/ 、https://www.theregister.com/2026/11/16/microsoft-blames-monster-email-outage-on-software-defect-introduced-in-july-fix/5310026
- Microsoft のコードレッド(Reuters の報道を、引いた記事): https://www.howtogeek.com/microsoft-outages-hits-code-red-and-promises-quicker-recovery/ 、https://www.newsweek.com/microsoft-outage-outlook-update-code-red-12763963
- 24 時間が、99.9% の約束の、ほぼ 3 年分に当たる計算: https://finance.yahoo.com/markets/article/microsoft-declares-a-code-red-in-the-middle-of-a-patchpocalypse-193740712.html
- Microsoft の社長の記事(2026 年 12 月 8 日。"AI safety can't wait"): https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/
- Microsoft の白書(2026 年 12 月。"AI Safety Can't Wait"。65 頁): https://aka.ms/AISafetyPolicyPaper 。自分の製品の約束は 48 頁です。
- CVE-2026-142748(Microsoft の脆弱性のデータベース。2026 年 12 月 8 日に公開、12 月 9 日に改訂): https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748
- CVE-2026-105519(臨時の更新。2026 年 12 月 10 日): https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519
- HTTP.sys がカーネルで動く事(IIS の仕組みの説明): https://learn.microsoft.com/en-us/iis/get-started/introduction-to-iis/introduction-to-iis-architecture
- .NET Framework が Windows の部品である事: https://learn.microsoft.com/en-us/lifecycle/faq/dotnet-framework
- Kestrel が IIS も HTTP.sys も要らず、OS とは別に直される事: https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/
- 新しい .NET が Windows の版に縛られない事: https://learn.microsoft.com/en-us/dotnet/core/install/windows
- nginx を動かしたまま入れ替える手順: https://nginx.org/en/docs/control.html
- Edge の IE モードが攻撃に使われた事と、ボタンを消した事(Microsoft の Edge のセキュリティのチーム。2025 年 10 月 8 日): https://microsoftedge.github.io/edgevr/posts/Changes-to-Internet-Explorer-Mode-in-Microsoft-Edge
- IE モードが Internet Explorer 11 の MSHTML を使う事: https://learn.microsoft.com/en-us/deployedge/edge-ie-mode
- 新しい Outlook が WebView2 の上に作られている事: https://learn.microsoft.com/en-us/microsoft-365-apps/outlook/overview-new-outlook-windows
- WebView2 が Edge を表示の部品に使う事と、自動で入る事: https://learn.microsoft.com/DeployOffice/webview2-install
- ヨーロッパ向けの Windows の変更(2025 年 6 月 2 日): https://blogs.windows.com/windows-insider/2025/06/02/updates-to-windows-for-the-digital-markets-act/
- .NET の公式ブログの 12 月の更新の記事(2026 年 12 月 8 日): https://devblogs.microsoft.com/dotnet/dotnet-and-dotnet-framework-december-2026-servicing-updates/
- ASP.NET の製品の頁: https://dotnet.microsoft.com/en-us/apps/aspnet
- CISA の「悪用が知られている脆弱性」の一覧(2026 年 12 月 9 日に追加): https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- 「NemesIIS」の解説の例: https://www.tenable.com/blog/cve-2026-142748-nemesiis-faq-remote-code-execution-in-microsoft-iis-asp-net-framework 、https://www.cert.europa.eu/publications/security-advisories/2026-024/
- Microsoft のセキュリティのブログの、臨時の更新の記事(2026 年 12 月 10 日): https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519
- ナデラが社員に書いた文(2024 年 5 月 3 日。"Prioritizing security above all else"): https://blogs.microsoft.com/blog/2024/05/03/prioritizing-security-above-all-else/ 。書いてある事を、短くまとめています。

「私たちには、そう見えます」「順番が逆です」「本来は、IIS も OS から外す改修をするべきでした」「大きくなりすぎています」と書いた所は、aiseed.dev の考えです。「Windows Server の更新と再起動には、時間が掛かります」は、サーバーを運用した経験から書いています。
