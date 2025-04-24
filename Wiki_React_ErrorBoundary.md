# ErrorBoundaryの使い方
+ 通常のReactにおけるエラー処理は, アプリ全体が固まる.
+ ErrorBoundaryを使って, 例外を捕捉してアプリ内で例外を飲み込める.
+ ErrorBoundaryを用いて特定のエラー発生領域のみを非表示にしたりできる.

## 参考
+
+

## インストール
+ 'npm install react-error-boundary'

## ErrorBoundaryの基本
+ 例外が出そうなコンポーネントをErrorBoundaryコンポーネントでくくる.
+ fallback属性で代替コンポーネントを表示する.

```
<ErrorBoundary onError={err => alert(err.message) .../>
```

```
ErrorThrow.js

export default function ErrorThrow() {
  // 無条件に例外を発生させるコンポーネント
  throw new Error('Error is occuored')
  return(<p>正しく実行しました(されない..)</p>)
}
```

```
ErrorRoot.js

import { ErrorBoundary } from 'react-error-boundary'
import ErrorThrow from './ErrorThrow'

export default function ErrorRoot() {
  return (
    <>
      <h3>ErrorBoundaryの基本</h3>
      <ErrorBoundary fallback={<div>エラーが発生しました</div>}>
        <ErrorThrow />
      </ErrorBoundary>
    </>
  )
}
```

```
Index.js


import ErrorRoot from './ErrorRoot'

react.render(
  <ErrorRoot />
)

```

