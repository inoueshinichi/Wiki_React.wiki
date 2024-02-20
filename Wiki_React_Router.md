# ReactRouterの基本
+ V6.xでブラウザ側でのリダイレクト機能が非推奨になった.
+ 根本原因: 本来リダイレクトで去るはずのページのHTMLをクライアント側が一旦受信してしまう.
+ クローラがこれを受け取ると不要なインデックスを追加してしまう恐れがある.
+ ブラウザ側でリダイレクトすると本来不要な処理が間に挟まるため、無駄な処理が増える.

## リダイレクト
+ 可能な限りサーバ側でリダイレクトのレスポンスを返す設計にする.
+ HTTP 301/302/のレスポンスをサーバ側がリクエスト側に返して, htmlページの遷移を実行する.




## インストール
+ `$ npm install react-router-dom --save`
+ `$ npm install --save-dev @types/react-router-dom`

## 参考
+
+

## 使い方

```
import {
  BrowserRouter,
  Routes,
  Route,
  Link,
  useNavigator // Redirect
} from "react-router-dom";

<React.Fragment>
  <BrowserRouter>
    <Routes>
      <Route path="..." element={ <MyComponent /> } />
      <Route path="..." element={ <MyCom2 myprop={props} /> }/>
    </Routes>
  </BrowserRouter>
</React.Fragment>

```
