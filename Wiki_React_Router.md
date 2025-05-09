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
+ useParam() : パスコンバータ情報 /path/to/:param[?], /path/to/*, {'*': keyword}
+ useSearchParam() : クエリ情報 /path/to/content?k=v
+ useLocation() : state属性 Web History API. シリアライズ可能な情報とURLパスの履歴をセットで管理できる.
+ useMatches() : handle属性 任意の型が利用できる.
+ useLoaderData() : loader属性
+ useRouteError, isRouteResponse() : error属性
+ Form : formのaction属性
+ loader : loader関数
+ action : action関数
+ element : Component関数
+ errorElement : ErrorBoudary関数
+ <Outlet context={...}/> OutletContext useOutletContext() : 配下コンポーネントに情報を渡す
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

...

<Link to="...">リンクへ移動</Link>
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
+ loader : ({params}) => return ●; paramsは, Fetch APIのRequestオブジェクトなど. useLoadData()関数も使う. データ取得のためのローダー関数
+ action : ルートは以下をサブミットしたときに呼び出されるアクション関数(Form関連)
+ element : Route要素
+ errorElement : ルーティング/ローディング際のエラー時に描画するReact要素. useRouteError()関数を使う. エラー(例外)はバブリングする.
+ handle : アプリ固有のデータ
+ lazy : 遅延読み込み用の関数

#### Fetch APIのRequestオブジェクトのプロパティ
+ body : ReadableStream型
+ cache : キャッシュモード
+ headers : Headers型
+ method : リクエストメソッド
+ mode : クロスオリジン設定
+ referrer : リクエスト元アドレス(リファラ)設定
+ url : リクエスト先URL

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
import React from 'react';
import logo from './logo.svg';
import './App.css';


import {
  Route,
  Routes,
  RouterProvider,
  createBrowserRouter,
  createRoutesFromElements, // タグ形式をオブジェクト配列に変換する関数
} from 'react-router-dom'

import RouteApp from "./components/RouteApp"
import TopPage from "./components/TopPage"



export default function App() {

  const scaffold = createBrowserRouter(
    createRoutesFromElements(
        <Route path="/" element={ <RouteApp /> } >
          <Route  path="/top" element={ <TopPage /> } />
        </Route>
    )
  )

  return (
    <RouterProvider router={scaffold} />
  )
}
```

### 複数階層の入れ子

#### タグ表現の場合
+ 更に<Route>タグを追加してネストする

#### オブジェクト配列表現の場合
```
const routesLink = createBrowserRouter([
  { path: '/', element: <RouterApp/>,
    children: [
      { path: '', element: <TopPage/> },
      { path: 'article', element: <ArticlePage/> },
      { path: 'about', element: <AboutPage/> },
    ]
  } 
])
```

## Outletによるリンク先表示領域の作成
```
import { 
  Link,
  Outlet,
} from "react-router-dom"

export default RouteApp() {
  return (
    <>
      <ul>
        <li><Link to="/">トップ画面</Link></li>
        <li><Link to="/article">記事画面</Link></li>
        <li><Link to="/about">概要画面</Link></li>
      </ul>
      <hr />
      <Outlet />
    </>
  )
}
```


### NavLink要素
+ ナビゲーションに特化したリンク要素
+ リンクがactiveな場合に特別なスタイルを適用する.
```
<NavLink to="/">トップ</NavLink>
```

#### 特別なスタイルの適用方法
1. className属性に関数を指定
2. style属性にオブジェクト形式で直接CSSを記入する

#### リンクの状態を知るプロパティ
+ isActive `<NavLink className={}/>`
+ isPending `<NavLink style={}/>`

#### プロパティ
+ end属性: ルーティングにおけるパスマッチングの厳密性を考慮. e.g. 末尾の`/`なしを`/`ありと判断するなど.


### Link要素

#### <Link>要素で利用できる主な属性

##### replace属性
+ JSの`location.replace`に相当. HistoryAPIのページスタックのページ要素自体を書き換える.
+ ブラウザーの履歴に記録されず、「戻る」ボタンが使えなくなる
```
<Link to="/about" replace>ページ書き換え</Link>
```

##### relative属性
+ ReactRouterはルート定義を起点とした階層ルートでコンポーネント指定を基本とするが、相対パスが使えるようになる.
```
const routesLink = createBrowserRouter(
  createRoutesFromElements(
    <Route element={<RouteApp/>}/>
      <Route path="/" element={<TopPage/>}/>
      <Route path="/article" element={<Article/>}/>
      <Route path="/article/info" element={<InfoPage/>}/>
    </Route>
 )
)


// 絶対パス指定の場合
export default function InfoPage() {
  return (
    <>
      <p>Infoページです。</p>
      <Link to="..">トップページ</Link>
    </>
  )
}


// 相対パス指定の場合
export default function InfoPage() {
  return (
    <>
      <p>Infoページです。</p>
      <Link to=".." relative="path">記事</Link>
  )
}
```
+ デフォルト: relative="route"

##### reloadDocument属性
+ ページ全体をリフレッシュする
```
<Link to="/" reloadDocument>トップ</Link>
```


### navigation
+ プログラムからのページ移動
+ navigate(to[, opts]) リンク先パス
+ navigate(delta) ページ履歴スタックの移動量
+ History APIのgoに相当.
#### opts
+ replace: 履歴を追加しないリンクを生成
+ state: リンク先に対して値を渡す. state属性
+ relative: 相対パス扱い.
+ preventScrollReset: スクロール復元無効化

```
import {
  useNavigate
} from 'react-router-dom'

export default function AboutPage() {
  const navigate = useNavigate()
  const handleClick = () => navigate('/')

  return (
    <>
      <p>Aboutページ</p>
      <button type="button" onClick={handleClick}>
        トップページへ移動
      </button>
    </>
  )
}
```

## Router機能(リンク元からリンク先へ値渡し)
| 機能名 | メソッド | 引数 |
| :-- | :-- | :-- |
| ルートパラメータ | useParam | path/to/:param |
| クエリパラメータ | useSearchParam | ?key=value |
| リンク固有情報 | useLocation | History APIのstate属性 |
| コンポーネント間状態管理 | OutletContext, useOutletContext | `<Outlet context={■, set■}/>` |
| ルート固有情報 | useMatch, useMatchs | handle属性 |


### ルートパラメータ
```
<Route path="/book/:isbn" element={<BookPage/>}/>


// BookPage.js
import { useParams } from 'react-router-dom'
export default function BookPage() {
  const params = useParams()
  return (
    <p>ISBNコード: {params["isbn"]}</p>
  )
}
```
+ "/book/:isbn?"は、省略可を示す.
+ 可変長パラメータ "/book/*"
```
params = useParams()
const value = params['*']

or 

const { '*': keywords } = useParams()
```

### クエリパラメータ
```
<Route path="/bookQuery" element={<BookQueryPage/>}/>

<NavLink to="/bookQuery?isbn=978-4-8156-1336-5">

// BookQueryPage.js
import { useSearchParams } from 'react-router-dom'
export default function BookQueryPage() {
  const [params, setParams] = useSearchParams()
  return (
    <p>ISBNコード: {params.get('isbn')}</p>
  )
}
```
+ paramsは, ブラウザ標準のURLSearchParamsオブジェクト
+ params.get(name)
+ params.getAll(name)
+ params.has(name)
+ ページを一意に特定するための情報 -> ルートパラメータを使用する. そうでない場合, クエリ情報を利用する.


### リンク固有情報
+ state属性を使う
+ History APIのシリアライズ可能なオブジェクトなら何でも格納できる変数を用いている
+ 履歴単位で状態を管理するための情報
+ 動的な情報のために使用する

```
<Route path="/bookState" element={<BookStatePage/>}/>

<NavLink to="/bookState" state="978-4-8156-1336-5"/>

// BookStatePage.js
import { useLocation } from 'react-router-dom'
export default function BookStatePage() {
  const { state: isbn } = useLocation() // Locationオブジェクトをデストラクチャリング
  return (
    <>
      <p>ISBNコード: {isbn}</p>
    </>
  )
}
```
+ Locationオブジェクトは, windowのプロパティ.
+ pathname state
+ search key
+ hash


### コンポーネント間状態管理
+ ルートで連結している親コンポーネントから子コンポーネントに情報を渡す.

```
createRoutesFromElements(
  <Route element={<RouterParam/>}>
    <Route element={<TopPage/>}/>
  </Route>
)

// RouterParam.js
import { useState } from 'react'
import { NavLink, Outlet } from 'react-router-dom'

export default function RouterParam() {
  const [count, setCount] = useState(0)

  return (
    <>
      <p>アクセス数: {count}</p>
      <Outlet context={[count,setCount]}/>
    </>
  )
}


// TopPage.js
import { useEffect } from 'react'
import { useOutletContext } from 'react-router-dom'

export default function TopPage() {
  const [, setCount] = useOutletContext()

  useEffect(() => setCount(c => c+1), [setCount])

  return <p>トップページ</p>
}
```

### ルート固有情報
＋ <Route>要素に対してhandle属性を用いて任意の情報をリンク先に渡す.
+ handle属性を取得するのはuseMatches関数.
+ 戻り値は次のプロパティを持つオブジェクト配列
```
[
  {
    id: ルートを特定するid値,
    pathname: パス名,
    data: ローダーから取得したデータ,
    params: パラメータ情報,
    hendle: handle属性から渡された値,
  },
  ...
]
```


```
// RoutesHandle.js
import {
  Route,
  createBrowserRouter,
  createRoutesFromElement
} from 'react-router-dom'

import TopPage from './TopPage'
import BookPage from './BookPage'
import RouterParam from './RouterParam'

const routesHandle = createBrowserRouter(
  <Route element={<RouterParam/>}>
    <Route path="/" 
      element={<TopPage/>}
      handle={{
        title: 'トップ',
        keywords: 'React, Router, JS',
        description: '内容'
      }}
     />
    <Route path="/book/:isbn?"
      element={<BookPage/>}
      handle={{
        title: "書籍詳細 - %s",
        keywords: "React, %s",
        description: "%s"
      }}
    />
  </Route>
)

export default routesHandle

// Index.js
import routesHandle from "./RoutesHandle"
import { HelmetProvider } from "react-helmet-async"

export default function Index() {
  return (
    <HelmetProvider>
      <RouterProvider router={routeHandle} />
    </HelmetProvider>
  )
}

// MyHeader.js
import { Helmet } from 'react-helmet-async'
import { useMatches } from 'react-router-dom'

export default function MyHeader(props) {
  let {
    title = "React入門",
    keywords = "React, JS, フレームワーク",
    description = "React"
  } = useMatches().at(-1).handle ?? {}

  title = title.replace('%s', props.title)
  keywords = keywords.replace('%s', props.keywords)
  description.replace('%s', props.description)
  
  // <header>要素に埋め込む要素を準備
  return (
    <Helmet>
      <title>{title}</title>
      <meta name="keywords" content={keywords}/>
      <meta name="description" content={description}/>
    </Helmet>
  )
}

// TopPage.js
import MyHeader from './MyHeader'
export default function TopPage() {
  return (
    <>
      <MyHeader />
      <p>トップページ</p>
    </>
  )
}

// BookPage.js
import MyHeader from './MyHeader'
import books from '...'

export default function BookPage() {
  const { isbn='978-4-8156-0812-9' } = useParam()
  const { title, summary } = books.find(b => isbn === b.isbn)
  return (
    <>
      <MyHeader title={ title } keywords={ title } description={ summary }/>
      <p>ISBNコード: {isbn}<p>
    </>
  )
}
```
+ npm install react-helmet-async

