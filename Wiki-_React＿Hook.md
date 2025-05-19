＃ React Hook

## 参考
+
+

## フックの種類

### ステート管理
+ useState
+ useReduce
+ useContext

### 副作用
+ useEffect
+ useLayoutEffect
+ useInsertionEffect

### オブジェクト参照
+ useRef
+ forwardRef
+ useImperativeHandle

### メモ化
+ useMemo
+ useCallback
+ memo

### 遅延評価
+ useTransition
+ useDefferedValue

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

const MyTextBox = forwardRef(({ label, ref }) => {
  return <label>{ label }: <input type="text" size="15" ref={ref} /></label>
})

export default MyTextBox
```

