# React Portalの使い方
+ コンポーネント配下のコンテンツを任意の領域に描画できる
+ Reactアプリの範囲外にもコンポーネントを描画できる
+ リファクタリングで有効?

## 参考
+
+

## 基本
+ createPortal()メソッドを使う

```
// dialogをbody直下で実行する
<html>
<head>...</head>
<body>
  <div id="dialog"></div>

  <div id="root">
    <form>
      <button type="button">...</button>
      createPortalメソッド
      <div className="dialog">
        <p>Portalで生成されたダイアログ</p>
        ...
      </div>
    </form>
  </div>
</body>
</html>
```

## ポータルによるダイアログ実装
```
PortalBasic.js
import { useState } from "react"
import { createPortal } from "react-dom"
import "./PortalBasic.css"

export default function PortalBasic() {
  const [show, setShow] = useState(false)
  const handleDialog = () => setShow(show => !show)

  return (
    <Fragment>
      <form>
        <button type="button" onClick={ handleDialog } disabled={ show }>
          ダイアログを表示
        </button>
        { show && createPortal(
          <div className="dialog">
            <p>Portalで生成されたダイアログ</p>
            <button type="button" onClick={ handleDialog }>閉じる</button>
          </div>
          , document.getElementById('dialog')
        )}
      </form>
    </Fragment>
  )
}
```