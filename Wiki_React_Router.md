# ReactRouterの使い方
+ ブラウザでSAP(シングル・アプリケーション・ページ)を実現する際にルーティングさせる機能
+ ---
+ V6.xでブラウザ側でのリダイレクト機能が非推奨になった.
+ 根本原因: 本来リダイレクトで去るはずのページのHTMLをクライアント側が一旦受信してしまう.
+ クローラがこれを受け取ると不要なインデックスを追加してしまう恐れがある.
+ ブラウザ側でリダイレクトすると本来不要な処理が間に挟まるため、無駄な処理が増える.

## 参考
+
+

## インストール
+ `$ npm install react-router-dom --save`
+ `$ npm install --save-dev @types/react-router-dom`

## リダイレクト
+ 可能な限りサーバ側でリダイレクトのレスポンスを返す設計にする.
+ HTTP 301/302/のレスポンスをサーバ側がリクエスト側に返して, htmlページの遷移を実行する.


## ReactRouterの機能一覧
+ useParam() : パスコンバータ情報 /path/to/:param?
+ useSearchParam() : クエリ情報 /path/to/content?k=v
+ useLocation() : state属性 WebブラウザのLocation API
+ useMatches() : handle属性
+ useLoaderData() : loader属性
+ useRouteError, isRouteResponse() : error属性
+ Form : formのaction属性
+ loader : loader関数
+ action : action関数
+ element : Component関数
+ errorElement : ErrorBoudary関数
+ <Outlet context={...}/> OutletContext useOutletContext()
+ lazy : 遅延読み込み関数
 
## 例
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

## ルーティングテーブルの定義
+ createBrowerRouter(routes, opts)
+ routes: ルート定義. Routeオブジェクトの配列
+ opts: 動作オプション [オプション名:値,...]形式

```
import { createBrowserRouter } from 'react-router-dom'
const routesBasic = createBrowerRouter(...)
```

### Routeオブジェクトのプロパティ(主)
+ path : リクエストパス
+ index : インデックスルートであるか否か
+ children : 配下のルート定義
+ caseSensitive : 大文字と小文字を区別するか否か
+ loader : データ取得のためのローダー関数
+ action : ルートは以下をサブミットしたときに呼び出されるアクション関数(Form関連)
+ element : Route要素
+ errorElement : ルーティング/ローディング際のエラー時に描画するReact要素
+ handle : アプリ固有のデータ
+ lazy : 遅延読み込み用の関数

### ルーティングテーブルを作る方法(関数)
1. createBrowserRouter() : 一般的
2. createHashRouter() : ルートパスをハッシュ(#)として管理する. ※ Electron環境ではこれを使用する.
3. createMemoryRouter() : ルートをインメモリ上で管理. ※ 特殊

### optsの動作オプション
+ basename : ベース名
+ future : 有効にするFutureフラグ
+ window : 利用するwindowオブジェクト(主にテスト用途)


## ルーティングテーブルをタグ形式で表現する方法. 最も効率が良い
```
import {
  Route,
  createBrowerRouter,
  createRoutesFromElement, // タグ形式をオブジェクト配列に変換する関数
} from 'react-router-dom'

const routeBasic = createBrowserRouter(
  createRoutesFromElements(
    <Route element={ <RouteApp /> }>
      <Route path="/" element={ <TopPage/> } />
      <Route path="/article" element={ <ArticlePage /> } />
      <Route path="/about" element={ <AboutPage /> } />
    </Route>
  )
)
```

