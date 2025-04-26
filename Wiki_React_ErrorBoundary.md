# ErrorBoundaryの使い方
+ 通常のReactにおけるエラー処理は, アプリ全体が固まる.
+ ErrorBoundaryを使って, 例外を捕捉してアプリ内で例外を飲み込める.
+ ErrorBoundaryを用いて特定のエラー発生領域のみを非表示にしたりできる.
+ ErrorBoundaryはあくまで、描画過程で発生するエラーのみ捕捉できる.
+ イベントハンドラなどの非同期コードで発生するエラーは、デフォルトで捕捉対象外.
+ コンポーネント内で定義されたハンドラ内定義のエラーも同様に捕捉できない.
+ 捕捉できないエラーの対処は, useErrorBoundaryを使う.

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

## ErrorBoundaryで詳細なエラーメッセージを生成する
+ △ fallback属性を使う
+ ◯ fallbackRender属性を使う
+ onReset属性: リセット(リトライ)時のコールバック関数を登録.
+ 処理の流れ: ErrorBoundaryで囲ったコンポーネントでエラー発生 → fallbackRender属性 → onReset属性
```
ErrorRetryThrow.js

export default function ErrorRetryThrow() {
  // 60%の確率でエラーを発生させる
  if (Math.random() < 0.6) {
    throw new Error('Error is occurred')
  }
  return (
    <p>正しく描画されました</p>
  )
}


ErrorRetryRoot.js

import { ErrorBoundary } from 'react-error-boundary'
import ErrorRetryThrow from './ErrorRetryThrow'

export default function ErrorRetryRoot() {

  // エラー時に実行される処理
  const handleFallback = ({ error, resetErrorBoundary}) => {
    const handleClick = () => resetErrorBoundary()
    return (
      <div>
        <h4>以下のエラーが発生しました</h4>
        <p>{error.message}</p>
        <button type="button" onClick={handleClick}>Retry</button>
      </div>
    )
  }) // handleFallback

  // output
  const handleReset = () => console.log('Reset')
  return (
    <>
      <h3>ErrorBoundaryでfallbackRender属性を使う</h3>
      <ErrorBoundary onReset={handleReset} fallbackRender={handleFallback}>
        <ErrorRetryThrow />
      </ErrorBoundary>
    </>
  )

} // ErrorRetryRoot 
```

## useErrorBoundaryでErrorBoundaryで捕捉できない描画関連以外のエラーを補足する方法
+ 

```
import {
  useErrorBoundary
} from 'react-error-boundary'

export default function ErrorEvent() {
  const { showBoundary } = useErrorBoundary()
  const handleClick = () => {
    try {
      // コンポーネント内定義ハンドラー内で発生するエラー
      throw new Error('Error is occurred')
    } catch (e) {
      // ハンドラ内で発生したエラーをErrorBoundaryに引き継ぐ
      showBoundary(e)
    }
  }
  // showBoundary(error) -> ErrorBoundaryに例外情報を渡す
  // resetBoundary() -> ErrorBoundaryをリセットして配下のコンポーネントを再描画
}
```

