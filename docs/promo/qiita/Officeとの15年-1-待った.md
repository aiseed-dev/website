<!--
投稿先: Qiita(Qiita 15 周年記念カレンダー)
題: Microsoft Office との 15 年(1/4) Excel に Python が入るのを、待ちました
タグ: Qiita15th、Excel、Python、VBA、C#
状態: 投稿の状態は、README.md を見る
下の本文を、そのまま Qiita に貼る。【n 回目の URL】は、投稿した回の URL で埋める。
-->

この記事は、Qiita 15 周年記念カレンダーの記事です。

Qiita が始まったのは、2011 年の 9 月です。同じ年の 6 月に、Microsoft は、Office 365 を、始めました[^1]。Office が、購入して、自分のパソコンにインストールするアプリから、クラウドのサービスに、変わり始めた年です。

それから、15 年です。私は、2019 年まで、Excel を、使って来ました。2017 年には、Qiita に、「ExcelにPythonが搭載？」という記事を、書きました。Excel に、Python が入るのを、待ちました。2019 年に、待つのを諦めて、表の処理を、すべて、Python に、移しました。その記事から、9 年です。

この 15 年を、「Microsoft Office との 15 年」という題で、4 回に分けて、書きます。

1. Excel に Python が入るのを、待ちました(この記事)
2. データは、クラウドに、移されました(【2 回目の URL】)
3. 移した先では、Copilot が、全部を、読みます(【3 回目の URL】)
4. Office も、時代によって、変わるべきです。無ければ、AI で作ります(【4 回目の URL】)

## 15 年の、年表

| 年 | Microsoft の Office | 私 |
|---|---|---|
| 2011 年 | 6 月に、Office 365 が、始まる | 県民経済計算を、Excel で。9 月に、Qiita が始まる |
| 2016 年 | | C# から、Python に移る |
| 2017 年 | Excel に、Python を搭載する事を、検討している、というニュース | 「ExcelにPythonが搭載？」を、Qiita に書く |
| 2018 年 | 搭載されない | 続きの記事を書く(xlwings) |
| 2019 年 | | 搭載されないので、Excel を使うのを諦めて、すべて、Python で処理 |
| 2022 年 | インターネットから来たファイルのマクロを、初めから止める | |
| 2023 年 | Python in Excel の、試験版 | |
| 2024 年 | Python in Excel の、一般への提供。動くのは、クラウドの上 | |
| 2026 年 | | Office を、AI で、作っている |

## 15 年前: 毎日、Excel を、使っていました

2011 年には、徳島県の職員として、統計調査課で、県民経済計算を、担当していました。毎日、Excel を、使っていました。前の年には、産業連関表を作って、公開しました。県の中の産業が、互いに、どれだけ、売り買いしているかを、1 つの表にした物です。

108 の部門の表は、縦も、横も、108 です。数は、1 万を超えます。これも、Excel のファイルです。徳島県の産業連関表は、今も、県の頁に、Excel のファイルで、載っています[^2]。

Excel は、Macintosh Plus の時代から、使っていました。

## 2016 年に、C# から、Python に、移りました

私が、Python を、本格的に使い始めたのは、2016 年です。それまでは、C# でした。移ったのは、C# の限界が、分かったからです。

C# だけでは、結局、何も、出来ません。事実上、.NET を、使う事になります。その .NET が、変わりすぎます。

.NET Framework から、.NET Core へ。そして、.NET に、統一されました。.NET Core 1.0 が出たのが、2016 年の 6 月[^3]。.NET 5 に統一されたのが、2020 年の 11 月です[^4]。長い時間が、掛かっています。メンテナンスが、難しいのです。

### Entity Framework

中でも、データベースを扱う部品の、Entity Framework が、ひどい物でした。

- 新しい Entity Framework Core では、前の版の、画面で設計する形(EDMX)が、使えなくなりました。対応する予定も、ありません[^5]。
- 2019 年の 3.0 では、それまで動いていた問い合わせが、動かした時に、エラーで落ちる様に、なりました[^6]。
- 2022 年の 7.0 では、データベースへの接続の、初めの設定が、変わりました[^7]。

3.0 と 7.0 は、私が、C# を離れた後の事です。変更は、続いています。使う側は、そのたびに、直すしか、ありません。

SQL を、直に書くのも、手間です。C# は、型を付ける必要が、あるからです。C# で、手間を減らすなら、Dapper と、record です。それなら、Python で、足ります。

### 速さ

C# は、Python より、速いです。では、その速さが、要るでしょうか。

- ふつうの業務のシステムは、使う人の数が、それほど、多くありません。たとえば、千人が、10 秒に 1 回、画面を開いても、1 秒に、100 回です。Python で、十分に、捌けます。
- 利用者が待つ時間を決めているのは、データベースからの応答です。C# で書いても、縮むのは、1 回の画面で、1 ミリ秒ほどです[^8]。
- 防災の情報の様に、多くの人が、1 度に見るシステムも、あります。これは、情報を出すだけです。頁を、作り置きに、出来ます。
- 多くの人が、同時に、書き込むシステムは、GAFA の様な、大きなサービスの話です。ふつうの会社や、役所の、業務のシステムでは、ありません。

**GAFA のための道具と、やり方を、ふつうの会社が、そのまま、買わされています。** 使う人が、千人のシステムに、何億人のための仕組みは、要りません。

それで、2016 年から、Python を、使っています。

## 2017 年に、「ExcelにPythonが搭載？」を、書きました

Python を使い始めて、1 年たったころ、ニュースが出ました。Microsoft が、Excel に、Python を搭載する事を、検討している。利用者へのアンケートも、していました。

期待しました。そして、2017 年の 12 月に、Python Advent Calendar 2017 の記事として、「ExcelにPythonが搭載？」を、書きました[^9]。

記事の前半は、pandas の例です。Excel の表から、顧客の名前を、重複を除いて、取り出す。CSV のファイルを、Excel のファイルに、変える。集計した表を、入力用の一覧に、戻す。VBA では、セルを、1 つずつ回るループを、書く事になります。pandas では、数行です。

```python
import pandas as pd

df = pd.read_excel("sample.xlsx")
df["顧客"].drop_duplicates().to_clipboard(index=False)
```

これは、当時の記事の、初めの例と、同じ処理です。Excel のファイルを読んで、顧客の列の重複を除いて、クリップボードに、出します。9 年たった今の pandas でも、同じ書き方で、動きます。

記事には、こう書きました。

> VBAはOffice 97以降実質的な機能の追加がされていません。

VBA は、Excel が起動していないと、使えません。VBA を書く画面では、バージョン管理も、難しいです。pandas は、Linux のサーバーでも、動きます。それで、VBA の代わりに、Python で、マクロを書ける様になる事を、期待しました。

## 2018 年に、続きを、書きました

1 年たっても、搭載されませんでした。アンケートの後の、詳しい話も、出て来ませんでした。Excel のチームは、2018 年の 11 月に、Reddit で、「それまでは、PyXLL や、xlwings の様な、良い道具が在ります」と、答えています。

そこで、Python その2 Advent Calendar 2018 の記事として、「ExcelにPythonが搭載？その後 - xlwings を使おう」を、書きました[^10]。xlwings というライブラリーで、Python から、Excel を操作する方法と、Excel の関数と、マクロを、Python で書く方法です。

ただし、xlwings を使うには、同じマシンに、Excel が必要です。そのため、Linux では、使えません。Excel の関数を、Python で書けるのは、Windows 版だけでした。

## 2019 年に、Excel を使うのを、諦めました

その後も、搭載されませんでした。2019 年に、Excel を使うのを、諦めました。それからは、表の処理も、すべて、Python で、しています。

## 今: Python は、Excel に、入りました。動くのは、クラウドの上です

Python in Excel は、2023 年 8 月に、試験版が出ました。2024 年 9 月に、一般への提供が、始まりました[^11]。セルに `=PY` と入れると、その中に、Python が、書けます。表のデータは、`xl()` という関数で、取ります[^12]。

2017 年の記事から、7 年です。しかし、待っていた物では、ありませんでした。

- Python は、Microsoft のクラウドの上で、動きます[^13]。自分のパソコンの Python は、使われません[^14]。
- インターネットに、繋がっていないと、使えません[^14]。
- 有料の、Microsoft 365 の契約が、要ります。買い切りの、個人向けの Excel では、使えません[^15]。
- 外のファイルを読む、`pandas.read_excel` と、`pandas.read_csv` は、使えません[^12]。上の、2017 年の例は、Python in Excel の中では、動きません。
- VBA の代わりには、なりません。Python のコードは、ブックの中のマクロにも、VBA にも、届きません。Excel に返せるのは、値と、画像だけです[^13]。

VBA の方は、どうでしょうか。Microsoft は、2022 年 7 月から、インターネットから来たファイルのマクロを、初めから止める様に、しました[^16]。止めただけです。VBA に、新しい機能が、足された訳では、ありません。

VBA の代わりに、自分のパソコンの Python で、マクロを書く。待っていたのは、それです。9 年たった今も、Excel には、ありません。

## 変わった事と、変わらない事

- **変わらない事**: VBA。pandas の、数行のコード。そして、Qiita のカレンダーに、Excel と Python の記事を、書いている事。
- **変わった事**: Python が、だれでも知っている言語に、なった事。私が、Excel を使うのを、やめた事。Python が、Excel に、入った事。ただし、動くのは、Microsoft のクラウドの上です。

次の回では、なぜ、こうなったのかを、Microsoft の CEO の言葉から、考えます。

[^1]: Office 365 の開始(2011 年 6 月 28 日): https://news.microsoft.com/source/2011/06/28/microsoft-launches-office-365-globally/
[^2]: 徳島県の産業連関表: https://www.pref.tokushima.lg.jp/statistics/year/io/
[^3]: .NET Core 1.0: https://devblogs.microsoft.com/dotnet/announcing-net-core-1-0/
[^4]: .NET 5.0: https://devblogs.microsoft.com/dotnet/announcing-net-5-0/
[^5]: EF Core と EF6 の比較(EDMX の対応): https://learn.microsoft.com/en-us/ef/efcore-and-ef6/
[^6]: EF Core 3.0 の、互換性の無い変更: https://learn.microsoft.com/en-us/ef/core/what-is-new/ef-core-3.x/breaking-changes
[^7]: EF Core 7.0 の、互換性の無い変更: https://learn.microsoft.com/en-us/ef/core/what-is-new/ef-core-7.0/breaking-changes
[^8]: TechEmpower の、データベースを使う試験(23 回目)の数です。要求が少ない時の、1 回の応答は、ASP.NET Core が 1.18 ミリ秒、FastAPI が 2.36 ミリ秒でした。1 台で捌ける量は、C# の方が、何倍も、多いです。それが効くのは、4 つ目の様な、大きなサービスです。 https://www.techempower.com/benchmarks/#hw=ph&test=fortune&section=data-r23
[^9]: ExcelにPythonが搭載？(2017 年 12 月 20 日): https://qiita.com/yniji/items/2e80ace081c4b59bc327
[^10]: ExcelにPythonが搭載？その後 - xlwings を使おう(2018 年 12 月 24 日): https://qiita.com/yniji/items/b38bc312e860027108ac
[^11]: Python in Excel の、一般への提供: https://techcommunity.microsoft.com/blog/excelblog/python-in-excel-%E2%80%93-available-now/4240212
[^12]: Get started with Python in Excel: https://support.microsoft.com/en-us/office/get-started-with-python-in-excel-a33fbcbe-065b-41d3-82cf-23d05397f53d
[^13]: Data security and Python in Excel: https://support.microsoft.com/en-us/office/data-security-and-python-in-excel-33cc88a4-4a87-485e-9ff9-f35958278327
[^14]: Introduction to Python in Excel: https://support.microsoft.com/en-us/office/introduction-to-python-in-excel-55643c2e-ff56-4168-b1ce-9428c8308545
[^15]: Python in Excel availability: https://support.microsoft.com/en-us/office/python-in-excel-availability-781383e6-86b9-4156-84fb-93e786f7cab0
[^16]: インターネットから来たファイルのマクロを、初めから止める設定: https://learn.microsoft.com/en-us/microsoft-365-apps/security/internet-macros-blocked
