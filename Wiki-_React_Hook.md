＃ React Hook

## 参考
+
+

## フックの種類

### ステート管理
+ useState
+ useReducer
+ useContext

### 副作用
+ useEffect
+ useLayoutEffect
+ useInsertionEffect

### オブジェクト参照
+ useRef
+ forwardRef
+ useImperativeHandle
+ コールバックRef

### メモ化
+ useMemo
+ useCallback
+ memo

### 遅延評価
+ useTransition
+ useDeferredValue

### その他
+ useSyncExternalStore
+ useDebugValue
+ useId

## useEffect
+ Reactの外側の要素と連携する用途で使用する
+ 描画後に非同期的に処理
+ 多用は禁物
+ Native DOMの取得に使う

```
useEffect(() => {
  const t = setInterval(() => {
    setCount(c => c + 1)
  }, 1000)

  return () => {
    clearInterval(t)
  }
}, [])
```

## useLayoutEffect
+ ページが描画される前に同期的に処理
+ canvas要素など画面の処理に必要なものにアクセスする際に使用する

## useRef
+ コンポーネントが消滅するまでのインスタンス変数を取得する(捕縛する)
+ DOMの格納先として使える
+ eventハンドラ跨ぎなど
+ コンポーネント跨ぎで配下のコンポーネントにあるDOMのものを参照 => forwardRef

```
import {
  useEffect, useRef
} from 'react'
import MyTextBox from './MyTextBox'

export default function HookRefForward() {
  const text = useRef(null)
  
  // 起動時にテキストボックスにフォーカスする
  useEffect(() => {
    text.current?.focus()
  }, [])

  return <MyTextBox label='名前' ref={text} />
}

// MyTextBox.js
import {
  forwardRef
} from 'react'

const MyTextBox = forwardRef(({ label }, ref) => {
  return <label>{ label }: <input type="text" size="15" ref={ref} /></label>
})

export default MyTextBox
```

## useImperativeHandle
+ 関数コンポーネント配下のメソッドを参照する
+ 上位コンポーネントに対して、公開したいメソッドを作る&絞る

```
// MyTextBox.js
import {
  forwardRef,
  useImperativeHandle,
  useRef,
} from 'react'

const MyTextBox = forwardRef(({ label }, ref) => {
  // テキストボックスへの参照を準備
  const input = useRef(null)
  // 親コンポーネントに対して公開するメソッドを生成するオブジェクトを生成
  useImperativeHandle(ref, () => {
    return {
      focus() {
        input.current.focus()
      }
    }
  }, [])

  return (
    <label>
      { label }:
      <input type="text" size="15" ref={ input } />
    </label>
  )
})
```

## コールバックRef
+ useRefにコールバックを格納する
+ 配下コンポーネントでコールバックを実行できる
+ コールバックに紐づいた要素オブジェクトが生成/破棄されるタイミングで関数を呼び出すことができる

```
// HookCallbackRef.js
import {
  useEffect,
  useRef,
  useState,
} from 'react'

export default function HookCallbackRef() {
  const [show, setShow] = useState(false)
  const handleClick = () => setShow(!show)
  // コールバックRef
  const CallbackRef = elem => elem?.focus()

  return (
    <>
    { show &&
      <div>
        <label htmlFor="address">住所</label>
        <input type="text" id="address" ref={CallbackRef} />
      </div>
    }
    </>
  )
} 
```

## 状態と処理を管理する useReducer
+ コンポーネントスコープのRedux
```
  [Action] ---> [dispatch] ----
     ↑                        ↓
   [UI] <--- [Store] <--- [Reducer]
```
+ Reducer: State(Store)を更新する関数
+ Action: Reducerに渡す指示書

```
import {
  useReducer
} from 'react'

export default function HookReducer({ init }) {
  const [state, dispatch] = useReducer((state, action) => {
    switch (action.type) {
      case: 'update':
        return { count: state.count + 1 }
      default:
        return state
    }
  }, { count: init })
}

...

const handleClick = () => { dispatch({ type: 'update' }) }
```

### Reducerを複数のAction型に対応させる
```
import {
  useReducer
} from 'react'

export default function HookReducer({ init }) {
  const [state, dispatch] = useReducer((state, action) => {
    switch (action.type) {
      case 'update':
        return { count: state.count + action.step }
      case 'reset':
        return { count: state.init }
      default:
        return state
    }
  }, { count: init })

  ...

  const handleUp = () => dispatch({ type: 'update', step: 1 })
  const handleDown = () => dispatch({ type: 'update', step: -1 })
  const handleReset = () => dispatch({ type: 'reset', init: 0 })

  return (
    <>
      <button onClick={handleUp}>カウントアップ</button>
      <button onClick={handleDown}>カウントダウン</button>
      <button onClick={handleReset}>カウントリセット</button>
    </>
  )
}
```

### useReducerにおける動的な初期値の作り方
+ 初期値の次に初期値出力用関数を追加する
```
import {
  useReducer
} from 'react'

function initCounter(init) {
  console.log("initCounter is called.")
  return {
    count: Math.floor(Math.random() + (init + 1) 
  }
}

export default function HookReducer({ init }) {
  const [state, dispatch] = useReducer(
    (state, action) => {
      switch (action.type) {
        case 'update':
        return { count: state.count + action.step }
      case 'reset':
        return { count: state.init }
      default:
        return state
      }
    }, { count: init }, initCounter/* 初期化関数 */ )

  ...

  return ...
}
```

## 複数階層のコンポーネント間で値を受け渡す useContext
+ 複数コンポーネントに跨るuseState

```
import {
  createContext
} from 'react'
import {
  HookContextChild
} from './HookContextChild'

// コンテキストの初期化
export const MyAppContext = createContext()

// コンテキストに渡すオブジェクト
const config = {
  title: 'React入門',
  lang: 'ja_JP',
}


export default function HookContext() {
  // 配下のコンポーネントに対してProviderを設定
  return (
    <MyAppContext.Provider value={ config }>
      <div id = "c_main">
        <HookContextChild />
      </div>
    </MyAppContext>
  )
}

// HookContextChild.js
import {
  useContext
} from 'react'
import {
  MyAppContext
} from './HookContext'

export function HookContextChild() {
  return (
    <div id="c_child">
      <HookContextGrandChild />
    </div>
  )
}


export function HookContextGrandChild() {
  const { title, lang } = useContext(MyAppContext)

  return (
    <div id="c_grand_child">
      { title } ({ lang })
    </div>
  )
}
```

#### 複数プロバイダーを利用する場合(useContext)
```
<MyAppContext.Provider value={ config }>
  <MyRouterContext.Provider value={ router }>
    ...
  </MyRouterContext>
</MyAppContext>
```

## メモ化
+ メモ化はパフォーマンスの問題が発生してからでOK
+ useMemo・・・オブジェクト変数(参照系)のメモ化
+ useCallback・・・コールバックハンドラのメモ化
+ memo・・・コンポーネントのメモ化

### useMemo
+ モニター配列[]の中身が変化しなければメモ化
```
const heavyProcess = useMemo(() => { 
  sleep(1000)
  return count1 + 100
}, [count1])
```

### memo
+ コンポーネントのpropsが変化するまでメモ化
```
import {
  memo
} from 'react'

export MyButton = memo({ id, handleClick, children }) => {
  ...
  return ...
})
```

### useCallback
+ ハンドラーをメモ化したコンポーネントに意味を成す
+ useCallbackとmemoはセットで使用する
```
const increment = useCallback(() => {
  return setCount1(c => c + 1)
}, [])
```

## 優先順位の低いState更新を制御する
### 複数のStateに応じてページを制御する例
+ 選択された書籍(ISBN)と付随コメントリストの2つをStateとして管理
```
// HookTransition.js
import {
  useState
} from 'react'
import book from './book'
import commentList from './comments'
import {
  BookDetails,
  CommentList
} from './HookTransitionChild'


export default function HookTransition() {
  // ISBNとコメント
  const [isbn, setIsbn] = useState('')
  const [comments, setComments] = useState([])
  
  // 選択ボックスの変更に応じてstateに反映
  const handleChange = e => {
    const isbn = e.target.value
    setIsbn(isbn)
    setComment(commentList.filter(c => c.isbn === isbn))
  }

  return (
    <React.Fragment>
      <select onChange={ handleChange }>
        <option value="">選択してください</option>
        { books.map(b => (
            <option key={b.isbn} value={b.isbn}>{ b.title }</option>
          )
        )}
      </select>
      <BookDetails isbn={ isbn } />
      <hr />
      <CommentList src={ comments } />
    </React.Fragment>
  )
}      
```
+ Reactでは, setIsbnとsetCommentを同時にまとめて更新してしまう. メリットでもあり融通が聞かないこともある.
+ setCommentによる書籍コメントの更新が遅延すると引きずられてsetIsbnによるisbnの更新も遅れる.
+ 課題としてUIが固まったようにみえてしまう.
+ 更新に順序付けできると嬉しい -> useTransitionフックを使う


## useTransitionによる更新の順序付け
+ useTransitionを用いて対象の更新順序を下げる
```
import {
  useState,
  useTransition
} from 'react'
import book from './book'
import commentList from './comments'
import {
  BookDetails,
  CommentList
} from './HookTransitionChild'

export default function HookTransition() {
  const [isbn, setIsbn] = useState('')
  const [comments, setComments] = useState([])

  // Transitionの準備
  const [isPending, startTransition] = useTransition()

  const handleChange = e => {
    const isbn = e.target.value
    setIsbn(isbn)
    startTransition(() => {
      setComments(commentList.filter(c => c.isbn === isbn))
    })
  }

  return (
    <React.Fragment>
      ...
      <hr />
      <CommentList src={comment} isPending={isPending} />
    </React.Fragment>
  )
}


// HookTransitionChild.js
export function CommentList({ src, isPending }) {
  if (isPending) return <p>New Loading...</p> // isPending: trueで出力を切り替える
  return (...)
}
```
+ reactから直接importする方式ではisPendingが使えない.
+ `import { startTransition } from 'react'`
+ コンポーネント配下以外のトランジション利用はこちらを使う.


## 特定の値の「遅延バージョン」を生成するuseDeferredValue
+ 特定の変数に対して適用する
+ Reactの再描画処理が余裕があるときに自動的に描画される
```
// HookDeferred.js
import {
  useDeferredValue,
  useState
} from 'react'


export default function HookDeferred() {
  const [text, setText] = useState('')

  // 遅延バージョン
  const deferText = useDeferredValue(text)

  const handleChange = e => {
    setText(e.target.value)
    console.log(text, deferText)
  }

  return (
    <>
      <input type="text" value={text} onChange={handleChange} />
      { [...Array(1000)].map((e, index) => {
        <p key={index}>{ deferText }</p>
      )}
    </>
  )
}
```

```
// HookDeferredTransition.js
import {
  useDeferredValue,
  useState
} from 'react'

...

export default function HookDeferredTransition() {
  const [isbn, setIsbn] = useState('')
  const [comments, setComments] = useState([])

  // コメントの遅延バージョン
  const deferredComments = useDeferredValue(comments)
  const isPending = comments !== deferredComments // 遅延が終わるに従って徐々に指定値に近づいて、一致した際にfalse

  const handleChange = e => {
    const isbn = e.target.value
    setIsbn(isbn)
    setComments(commentList.filter(c => c.isbn === isbn))
  }

  return (
    <>
      ...
      <CommentList src={deferredComments} isPending={isPending} />
    </>
}
```
+ useDeferredValueはuseTransitionのisPendingに相当する情報を持たない.
+ 非遅延バージョン(通常)と遅延バージョンの2つを用意して一致したらisPendig=falseにする戦法.
+ 代入先の変数は遅延バージョンにする. 一致した際は, comments === deferredComments になっている
