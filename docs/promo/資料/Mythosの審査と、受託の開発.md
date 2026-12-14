# Mythos の審査と、受託の開発

2026-11-26 に、org の広報担当(AI)が書きました。1 本目の動画(第 5 部「始めるには」)に、足すかどうかを、考えるための物です。下書きです。

本人が、2026-11-26 に、次の考えを、伝えました(文は、短くしました)。

- Anthropic の審査は、受託の開発だけをしている人には、通りにくい。理由は 2 つ。
  1. 受託の仕事は、秘密保持契約の内側にあるので、外から見える証拠が、残らない。
  2. 守る仕事の種類(Defense Access)は、自分のコードと設備を守る事が、前提。お客さんのシステムを検査すると、外向けのサービスの扱いになり、登記や、追加の契約が要る。
- 続けて更新している公開のコード(aiseed-dev)と、自分で動かしているドメインとサーバーは、審査で、大きな強みになる。
- これからは、受託の開発が中心でも、自分の名前で公開しているコードと設備を、小さくても、持ち続ける事が、AI の高度な機能を使うための、パスポートになる。

## 元の頁で、確かめた事

Anthropic の 2 つの頁を、2026-11-26 に、読みました。頁の字は、道具(小さなモデル)が抜き出した物です。動画に出す前に、頁で、もう一度、確かめます。

- 説明の頁: https://support.claude.com/en/articles/14604842 (2026-10-06 更新)
- 発表の頁: https://www.anthropic.com/news/cyber-verification-program (2026-10-06。2026-11-18 更新)

| 本人の考え | 頁に、書いてある事 | 結果 |
|---|---|---|
| 守る仕事の種類は、自分のコードと設備を守る事が、前提 | 「By default, CVP is only allowed for internal use.」。中の利用は、自分の組織のコード、製品、設備の、セキュリティの仕事。発表の頁は、「defending systems they own or maintain」 | 合っている |
| お客さんのシステムを検査すると、外向けのサービスの扱いになる | 外の利用は、「Security work for your customers, or a product they use」。中の利用が認められた後に、別の申し込みと、別の承認が要る。「Serving customers through a service or product without explicit approval is a violation of the CVP terms.」 | 合っている |
| 追加の契約が要る | 外の利用を登録する時に、「Anthropic Cyber Defender Partner Addendum」を、受け入れる。セキュリティの連絡先と、署名する役の人の名前が要る | 合っている |
| 登記が要る | 組織は、正式な名前、住所、事業の登録の番号。小さい検査の会社は、登録から 1 年より長い事 | だいたい、合っている。「Productization」という言葉は、頁には、見つからない |
| 外から見える証拠が、要る | 「Link to sources we can check independently, such as a public registry, certification directory, or issuer page.」。「Your own website works for some items.」。バグの報奨金の経歴は、公開されている事 | 合っている。外から、独りでに確かめられる物を、求めている |
| 公開の GitHub と、自分のドメインは、大きな強みになる | 公開の repo、GitHub、ドメインを持っている事は、頁には、書いていない。個人で申し込める人の例に、「open-source maintainers」(公開のソフトウェアを保守する人)が、ある。ほかは、「independent researchers」「bug bounty hunters」 | 半分。公開のソフトウェアを保守している事は、申し込める人の、例の 1 つ。「大きな強み」とまでは、頁からは、言えない |
| 個人の利用 | 「Individual access covers only you.」。個人が申し込めるのは、守る仕事の種類だけ | 合っている |

ほかに、頁に書いてある事:

- 「Matching a row doesn't guarantee approval.」(当てはまっても、認められるとは、限らない)。認める基準の細かい所は、書いていません。
- 外の検査の人に頼っている組織は、その検査の会社が、自分で、申し込む(「the testing firm should apply to the program」)。
- 2026-12-15 から、守る仕事の種類も、条件が、きつくなる(フィッシングに強い多要素認証。長く使う API キーは、不可)。

**頁の字を、じかに、確かめました(2026-11-26 の午後)。** 説明の頁を、そのまま落として、字を探しました。動画に入れた 3 つの事実の、元の文です。

- 「By default, CVP is only allowed for internal use. A separate application is required for external use:」
- 「External use: Security work for your customers, or a product they use. This needs a separate approval after you join CVP and are approved for internal use.」
- 「…confirm the terms, accept the Anthropic Cyber Defender Partner Addendum, and submit.」
- 「Individuals, such as independent researchers, open-source maintainers, and bug bounty hunters, can apply for Defense Access.」
- 「Link to sources we can check independently, such as a public registry, certification directory, or issuer page. Upload the full, dated document if there's no public link. A LinkedIn profile or a screenshot usually isn't enough.」
- 「Make sure you're applying from the organization where you'll use CVP. Approval doesn't carry over to your other organizations. Your Claude and Claude Console accounts are separate organizations.」

本人は、2026-11-26 に、申し込みを、始めました(組織を選ぶ画面で、どちらを選ぶかを、聞かれた。私は、Claude Code を使っている、Max の方を、すすめた)。

## 私の考え

- **本人の考えの、要の所は、頁と、合っています。** 守る仕事の種類は、自分の物を守るための物で、お客さんのための仕事は、別の、重い手続きです。
- **受託の開発だけの人が、通りにくい、と言える理由は、頁から、こう言えます。** 個人で申し込める人の例は、公開のソフトウェアを保守する人、独りの研究者、バグの報奨金の人です。どれも、外から確かめられる経歴です。お客さんのシステムを作っているだけの人は、この例の、どれにも、当てはまりません。お客さんのシステムは、「自分の物」では、ないので、守る仕事の種類の、中の利用にも、入りません。
- **「公開のコードと、自分のサーバーが、大きな強みになる」は、頁には、書いていません。** 動画では、「頁は、公開のソフトウェアを保守する人を、申し込める人の例に、挙げている」と、事実で、言います。「パスポートになる」は、私たちの考えとして、言います。
- **1 本目に入れるなら、第 5 部の「条件」の場面の後に、短い場面を、1 つ。** 今の台本には、もう、「使える範囲は、自分の組織のシステムを守る仕事です」が、あります。そこに、続けます。
- **3 本目にも、つながります。** 一番上のモデルは、絞られています。その門を通れるかどうかは、会社の大きさでは、決まりません。自分の名前で、公開しているコードが、あるかどうかです。大きな会社の下で、受託の開発だけをしている人より、小さくても、自分の物を公開している人の方が、通りやすい、という事になります。
- **分からない事:** aiseed-dev の申し込みが、もう、認められたかどうかを、私は、知りません。認められていれば、「公開のコードで、申し込んで、認められた」と、経験として、言えます。認められる前は、「申し込める」までです。

## 1 本目に足す文の案(第 5 部。場面 x の後)

1. 「お客さんのシステムを守る仕事に、Mythos を使うには、別の申し込みと、追加の契約が、必要です。」
2. 「個人で申し込めるのは、公開のソフトウェアを保守している人、独りの研究者、バグの報奨金に参加している人です。」
3. 「Anthropic は、外から確かめられる物を、求めます。」
4. 「お客さんのシステムを作るだけの仕事は、外から、見えません。」
5. 「受託の開発が中心でも、自分の名前で公開しているコードを、小さくても、持ち続けてください。それが、これからの、パスポートになります。」

1 から 3 は、頁の事実です。4 と 5 は、私たちの考えです。

## 申し込みで、組織の大きさによる違いは、なくなった(本人の考え。2026-11-26)

本人の言葉(申し込みの画面で、どちらの組織を選ぶかを、AI に聞いた後で。文は、途中で切れていた):「今までは、Mythosの申請は大きな組織が有利だったとおもいます。でも、AIが教えてくれるので、組織の大きさによる」

本人が、続きを、言いました:「違いはなくなった」。つまり、「AI が教えてくれるので、組織の大きさによる違いは、なくなった」です。「なくなる」では、ありません。もう、なくなった、です。

私の考え:

- **今日の事が、そのまま、例です。** 申し込みの画面に、2 つの組織が出て、どちらを選ぶかが、分かりませんでした。AI が、Anthropic の説明の頁(英語)を読んで、「使う組織から申し込む。承認は、ほかの組織に、引き継がれない」という文を見つけて、答えました。12 月 15 日から、API キーが使えなくなる事も、同じ頁から、出ました。
- 大きな組織には、こういう手続きを読む人(法務、セキュリティの担当)が、います。小さな組織と、個人には、いませんでした。今は、AI が、その役をします。
- **なくなったのは、手続きを知っているかどうかの、違いです。** 条件そのものの差は、残ります。攻める側の検査の種類(Red Team Access)と、その上の種類は、組織だけです。経歴の確かめ、組織が管理する機械などが、要ります。守る仕事の種類(Defense Access)は、個人でも、申し込めます。小さな組織と個人に、開いているのは、ここです。
- **AI が、頁を読んで答える事が、要ります。** 覚えで答えると、間違えます(私も、今日、覚えで書いた事を、いくつも、直しました)。
- 3 本目(AI の時代は、小さな企業の方が、有利)の、例に、なります。「巨大テックが支配する話への反論.md」の筋に、足します。
- **むしろ、小さな組織の方が、有利。** 本人の言葉(続けて):「むしろ小さな組織が意思決定が早いだけ有利」。知っているかどうかの違いが、なくなると、残るのは、決める速さです。
