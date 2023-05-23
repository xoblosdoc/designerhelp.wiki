# 「変数値の出力（XMLファイルへ）」手順
**※当機能はバージョン1.8以降でサポートされています。**

この手順はXMLファイルに作業変数などの値を出力します。

# 設定の補足
* テンプレートXML文字列
    * 値を出力するXML文字列を指定します。
* テンプレートXMLファイル
    * 値を出力するXMLファイルを指定します。「テンプレートXML文字列」と同時に定義した場合は無視されます。
* テンプレートXMLファイルの文字コード
    * 「テンプレートXMLファイル」を出力先とする場合は、そのファイルの文字コードを指定します。
* 出力ファイル（必須）
    * 出力するファイルを指定します。
* 出力ファイルの文字コード
    * 出力ファイルの文字コードを指定します。
* 出力設定
出力する方法と位置を指定します。

## ＜出力設定の編集＞
### 基本設定
* この設定は有効ですか？
    * この設定が有効かどうかを指定します。<br>
    「いいえ」にすると、この出力設定は無効になり、出力されません。
* 出力の方法
    * テンプレートに値を出力する方法を指定します。

        設定値|説明
        ---|---
        「対象文字列を置換」|「置換対象/出力位置」に指定した文字列を出力値で置き換えます。
        「XPathで指定した場所に出力」|「置換対象/出力位置」にXPathを指定し、その位置に値を出力します。テンプレートがXML形式である必要があります。
        「全体を値で上書き出力」|テンプレートと「置換対象/出力位置」の指定は無視され、出力先ファイルに値が出力されます。この際、ファイルの内容は全て値となります。また、同じ設定が後ろにある場合、その設定の値で上書かれます。

* 置換対象/出力位置
    * 「出力の方法」によって指定内容が異なります。

        「出力の方法」の設定値|説明
        ---|---
        「対象文字列を置き換え」の場合|テンプレート中の置き換える対象文字列を指定します。
        「XPathで指定した場所に出力」の場合|出力位置を示すXPathを指定します。存在しない位置が指定された場合は出力されません。
        「全体を値で上書き出力」|この指定は無視されます。

* namespace定義
    * 明示的に名前空間を指定する場合に設定します。<br>
    この定義を空にすると、名前空間は無視されます。名前空間を指定しなくては値が取得できない場合は、ここでprefixとuriの組み合わせを定義します。XMLではデフォルト名前空間となっている場合でも、何らかの名前をつけて定義が必要です。

    #### ＜namespace定義の編集＞
    * 名前空間に関連付けるプリフィックス
        * 名前空間に関連付けるプリフィックスを指定します。空の場合は無視されます。<br>
        XMLで規定の名前空間となっている場合でも、空にせず何かしらの接頭辞を半角英数字で指定してください。`xml`と`xmlns`は指定できません。
    * 名前空間
        * プリフィックスに対応する名前空間をURIの形式で指定します。空の場合は無視されます。
* 値が出力できなかった場合エラーとしますか？
    * 置き換えキーワードが存在しなかった場合、またはXPathで指定した位置が特定できなかった場合は値が出力されません。その場合、エラーとするかどうかを指定します。
* 値
    * 出力する値を指定します。<br>
    出力する値に作業変数を使用する場合、作業変数が配列型※の場合があります。配列型の作業変数の要素をすべて出力するには「出力の方法」に XPathを指定する必要があります。そうでない場合は最初の要素のみが出力されます。<br>
    ※配列型は「作業変数へセット（テキストファイルから）」や「作業変数へセット（Excelファイルから）」手順などで作成できます。

### 詳細設定
**※以下はXPathのときのみ有効です。**
* 値の種類
    * 出力する値の種類を指定します。<br>
    「文字列値」：値は文字列として扱われます。XMLタグが含まれてもエスケープされ、タグとして扱われません。<br>
    「XMLの一部」：値はXMLとして解釈されます。XMLとして解釈できない場合はエラーとなります。
* 対象要素の子要素を出力値で置き換えますか？
    * 「はい」：対象の要素の子要素を出力値で上書きします。これにより、既存の子要素はなくなります。<br>
    「いいえ」：対象の要素の新しい子要素として追加します。
* 配列を出力する時、行につける要素名
    * 配列型の作業変数を出力する場合、各行の要素につける名前を指定します。<br>
    このとき、XMLタグ名の命名規則に違反しないよう指定する必要があります。<br>
    この設定を空にすると、行単位の要素とはせずに出力します。
* 配列を出力する時、列につける要素名
    * 配列型の作業変数を出力する場合、各列の要素につける名前を指定します。<br>
    このとき、XMLタグ名の命名規則に違反しないように指定する必要があります。<br>
    `|`（半角パイプ文字）でつないで複数の列に対する名前を指定できます。<br>
    この設定を空にするか、データの列に該当する位置に指定がない場合は
* 配列を出力する時、行と列を入れ替えますか？
    * 配列型の作業変数を出力する時、行と列の関係を入れ替えて出力するかを指定します。

# 設定の例
## テンプレート例
```xml
<?xml version="1.0" encoding="UTF-8"?>
<root>
    <genre>さんこうしょ</genre>
    <getDatasAt>2022-09-01T12:15:000Z</getDatasAt>
    <books>
        <book>
            <code>BK-San-00001</code>
            <ISBN>XXX-X-XXXXXX-XX-0</ISBN>
            <name>xoBlosのすすめ</name>
            <author>xobにゃん</author>
            <publisher>xoBlos出版</publisher>
            <comment></comment>
        </book>
        <book>
            <code>BK-San-00002</code>
            <ISBN>XXX-X-XXXXXX-XX-1</ISBN>
            <name>Excel入門</name>
            <author>Excel太郎</author>
            <publisher>Office出版</publisher>
            <comment></comment>
        </book>
        <book>
            <code>BK-San-00003</code>
            <ISBN>XXX-X-XXXXXX-XX-2</ISBN>
            <name>かんたんWord辞典</name>
            <author>Word花子</author>
            <publisher>Office出版</publisher>
            <comment></comment>
        </book>
        <book>
            <code>BK-San-00004</code>
            <ISBN>XXX-X-XXXXXX-XX-3</ISBN>
            <name>いまからできるxoBlos</name>
            <author>xobにゃん</author>
            <publisher>xoBlos出版</publisher>
            <comment></comment>
        </book>
    </books>
</root>
```

## 出力設定例
1. 文字列`BK-San`を`BK-SAN`に置き換える

    設定名|値
    ---|---
    出力の方法|対象文字列を置換
    置換対象/出力位置|`BK-San`
    値|`BK-SAN`

    ※全ての`BK-San`が置き換わります。

1. `genre`の値`さんこうしょ`を`参考書`に変更する

    設定名|値
    ---|---
    出力の方法|XPathで指定した場所に出力
    置換対象/出力位置|`/root/genre`
    値|`参考書`
    対象要素の子要素を出力値で置換しますか？|はい<br>※これを指定しないと、既存の値の後ろに出力される<br>（今回で言えば`さんこうしょ参考書`となる）

1. `books`配下の全ての`book`に`description`を追加

    設定名|値
    ---|---
    出力の方法|XPathで指定した場所に出力
    置換対象/出力位置|`/root/books/book`
    値|任意<br>今回は<br>`<description>追加されたDescriptionです。</description>`<br>を値とする
    値の種類|XMLの一部
    対象要素の子要素を出力値で置換しますか？|はい

1. `books`配下の`book`の`publisher`が`xoBlos出版`の`book`の`comment`の値を作業変数：`comment`にする

    設定名|値
    ---|---
    出力の方法|XPathで指定した場所に出力
    置換対象/出力位置|`/root/books/book[publisher='xoBlos出版']/comment`
    値|`$(tmp:comment)`<br>※作業変数は事前に定義されていると仮定
    追加するJSONキー名|`description`
    対象要素の子要素を出力値で置換しますか？|はい

## 出力例
上記設定で出力されたファイルが以下です。<br>
テンプレートからどこが変わったかを差分で表示しています。
```diff
<?xml version="1.0" encoding="UTF-8"?>
<root>
-    <genre>さんこうしょ</genre>
+    <genre>参考書</genre>
    <getDatasAt>2022-09-01T12:15:000Z</getDatasAt>
    <books>
        <book>
-            <code>BK-San-00001</code>
+            <code>BK-SAN-00001</code>
            <ISBN>XXX-X-XXXXXX-XX-0</ISBN>
            <name>xoBlosのすすめ</name>
            <author>xobにゃん</author>
            <publisher>xoBlos出版</publisher>
-            <comment></comment>
+            <comment>xoBlos出版の本です。</comment>
+            <description>追加されたDescriptionです。</description>
        </book>
        <book>
-            <code>BK-San-00002</code>
+            <code>BK-SAN-00002</code>
            <ISBN>XXX-X-XXXXXX-XX-1</ISBN>
            <name>Excel入門</name>
            <author>Excel太郎</author>
            <publisher>Office出版</publisher>
            <comment></comment>
+            <description>追加されたDescriptionです。</description>
        </book>
        <book>
-            <code>BK-San-00003</code>
+            <code>BK-SAN-00003</code>
            <ISBN>XXX-X-XXXXXX-XX-2</ISBN>
            <name>かんたんWord辞典</name>
            <author>Word花子</author>
            <publisher>Office出版</publisher>
            <comment></comment>
+            <description>追加されたDescriptionです。</description>
        </book>
        <book>
-            <code>BK-San-00004</code>
+            <code>BK-SAN-00004</code>
            <ISBN>XXX-X-XXXXXX-XX-3</ISBN>
            <name>いまからできるxoBlos</name>
            <author>xobにゃん</author>
            <publisher>xoBlos出版</publisher>
-            <comment></comment>
+            <comment>xoBlos出版の本です。</comment>
+            <description>追加されたDescriptionです。</description>
        </book>
    </books>
</root>
```
