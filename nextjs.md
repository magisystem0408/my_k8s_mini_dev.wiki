## reactv18について
### suspenceを理解する。

#### Streaming HTML
データ取得とHTMLの構成要素がで切るまで、suspense単位でHTML要素を返却する。
SSRなのに特定の範囲毎にHTMLの変更が行われる
`→suspenceをどの範囲で囲むかというのは非常に重要な設計になる`