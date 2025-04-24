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
```
ErrorThrow.js

```

```
ErrorRoot.js

import { ErrorBoundary } from 'react-error-boundary'
import ErrorThrow from './ErrorThrow'



```