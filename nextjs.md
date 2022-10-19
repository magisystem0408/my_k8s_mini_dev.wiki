## reactv18について
### suspenceを理解する。
`→suspenceはどの範囲で囲むかというのは非常に重要な設計になる`

`コンポーネントごとにサーバーサイドレンダリングする`を意識する。

#### Streaming HTML
データ取得とHTMLの構成要素がで切るまで、suspense単位でHTML要素を返却する。
SSRなのに特定の範囲毎にHTMLの変更が行われる


#### Selective Hydration
特定のハイドレーション処理を一時中断、別の箇所のハイドレーション処理を優先的に進められる機能がある

Hydrationとは、サーバー側で生成されたHTMLにJSの各ロジックを接続していくこと

以下の流れをsuspence単位切り分け、複数並行で進めることができる

Step01：SSRでHTMLをDL

Step02：JSを読み込み

Step03：画面を作る(ハイドレーション)