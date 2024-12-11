# Reactで利用できるイベント
+ Reactのイベントオブジェクトは, DOMネイティブオブジェクトをWrapしたSyntheticEvent(合成イベント)

## 参考
+ https://qiita.com/akifumii/items/539e4af7ed4d068c0144
+ 

## 使用例
```
const handleMousemove = e => {
  setScreen({ x: e.screenX, y: e.screenY })
  setPage({ x: e.pageX, y: e.pageY })
  setClient({ x: e.clientX, y: e.clientY })
  setOffset({ x: e.nativeEvent.OffsetX, y: e.nativeEvent.OffsetY })
}

return (
  <div id="main" onMouseMove={ handleMousemove } > ~ </div>
  )
}
```

### アニメーション
+ onAnimationStart: CSSアニメーションの開始時
+ onAnimationIteration: 次の周回が始まったとき
+ onAnimationEnd: CSSアニメーションの終了時

### クリップボード
+ onCopy: コピー操作時
+ onCut: 切り取り操作時
+ onPaste: 貼り付け操作時

### コンポジション
+ onCompositionStart: IMEが新しい変換セッションを開始したとき
+ onCompositionUpdate: IMEの現セッションに新しい文時が入力されたとき
+ onCompositionEnd: IMEの現在のセッションが終了/キャンセルされたとき

### ドラッグ&ドロップ
+ onDragStart
+ onDragEnd
+ onDragEnter
+ onDragLeave
+ onDragOver (数100ms単位でイベントが発生)
+ onDrop

### フォーカス
+ onFocus
+ onBlur

### キーボード
+ onKeyDown
+ onKeyUp

### マウス
+ onClick
+ onMouseEnter
+ onMouseOver
+ onMouseDown
+ onMouseUp
+ onMouseLeave
+ onMouseOut

### その他
+ onScroll
+ onWheel
+ onContextMenu

### エラー
+ onError

## イベントオブジェクト
+ e.target: イベント発生元の要素
+ e.currentTarget: イベントハンドラが登録されている要素

### イベントオブジェクトのメンバ
+ e.target.id: イベント発生元のid値を示す.
+ e.timestamp: イベント発生日時
+ e.bubbles: イベントがバブリングするか否か
+ e.cancelable: イベントをキャンセルできるか
+ e.defaultPrevented: `preventDefault`が呼び出されたか否か
+ e.isTrusted: イベントがユーザ操作によって発生したか否か
+ e.animationName: アニメーション名
+ e.elapsedTime: アニメーションの実行時間
+ e.clipboardData: クリップボード情報(DataTransferオブジェクト)
+ e.data: 入力中or確定した文字列
+ e.dataTransfer: ドラッグデータ(DataTransferオブジェクト)
+ e.relatedTarget: イベントによってフォーカスを得た(失った)要素
+ e.key: 押されたキーの値
+ e.altKey: Altが押されているか否か
+ e.ctrlKey: Ctrlが押されているか否か
+ e.metaKey: メタキー(WindowsキーやmacOSコマンドキー)が押されているか否か
+ e.shiftKey: Shiftキーが押されているか否か　
+ e.button: 押されたマウスボタン. 0: 左ボタン, 1: 中央ボタン, 2: 右ボタン
+ e.buttons: マウスのどのボタンが押されているか(複数の場合の合計値)
+ e.clientX: ブラウザ上のX座標
+ e.clientY: ブラウザ上のY座標
+ e.movementX: 直前のX座標との差分
+ e.movementY: 直前のY座標との差分
+ e.pageX: ベージ上でのX座標
+ e.pageY: ページ上でのY座標
+ e.screenX: 画面上でのX座標
+ e.screenY: 画面上でのY座標
+ e.nativeEvent.offsetX: コンポーネント(DOM)上でのX座標
+ e.nativeEvent.offsetY: コンポーネント(DOM)上でのY座標
+ e.deltaMode: デルタ値の単位
+ e.deltaX: スクロール量X
+ e.deltaY: スクロール量Y
+ e.deltaZ: スクロール量Z




#### e.eventPhase
+ イベント発生フェーズ

| 値 | メンバ名 | フェーズ |
| :-- | :-- | :-- |
| 0 | NONE | 未処理 |
| 1 | CAPTURING_PHASE | キャプチャーフェーズ |
| 2 | AT_TARGET | ターゲットフェーズ |
| 3 | BUBBLING_PHASE | バブリングフェーズ |

### イベントオブジェクトのメソッド
+ e.preventDefault(): 規定動作のキャンセル
+ e.stopPropagation(): イベントの伝播を停止

## イベントハンドラに任意の引数を渡す

### 例1
```
export default function EventArgs() {
  const current = (e, type) => {
    const d = new Data()
    switch(type) {
      case: 'data':
        console.log(`${e.target.id}: ${d.toLocalseDateString()}`)
        break
     ~
     }
  }

  return (
    <div>
      <button id="date" onClick={ e => current(e, "date") }>現在日付</button>
    </div>
  )
}
```

## JSX Propsの独自データ属性を利用する
+ JSX Propsの`data-XXX`は, イベントハンドラ内で`e.target.dataset.XXX`という独自データ属性にできる.
+ XXXは, 1: 小文字の英数字, 2: ハイフン(-), 3: ドット(.), 4: コロン(:)の4つから構成できる.

### 例2
```
export default function EventArgs2() {
  const current = e => {
    const type = e.target.dataset.type
    const d = new Date()
    switch(type) {
      case 'date':
        console.log(`#{e.target.id}: ${d.toLocalDateString()}`)
    }
  }
  
  return (
    <div>
      <button id='date' data-type='data' onClick={ e => current() }>現在時刻</button>
    </div>
  )
}
```

## イベントの伝播
+ キャプチャーフェーズ: windowからイベント発生元DOMまでの往路
+ ターゲットフェーズ: イベント発生元
+ バブリングフェーズ: イベント発生元DOMからwindowまでの復路

```
window
|
document
|
html
|
body
|
div
|
div (ターゲットフェーズ: イベント発生元を特定)
```
+ イベント処理はイベント発生元だけで実行されるとは限らない.
+ Reactはバブリングフェーズでイベントをキャプチャする

## バブリングフェーズでのイベントキャプチャ
+ Reactのデフォルトの挙動

```
export default function EventPropagation() {
  const handleParent = e => alert('#parent run')
  const handleMy = e => alert('#my run')
  const handleChild = e => alert('#child run')
  
  return (
    <div id='parent' onClick={ e => handlePanrent() }>
      親要素
      <div id="my" onClick={ e => handleMy() }>
        現在要素
        <a id="child" href="~" onClick={ e => handleChild() }>
          リンク(子要素)
        </a>
      </div>
   </div>
  )
}
```
1. アラート表示(#child run)
2. アラート表示(#my run)
3. アラート表示(#parent run)
4. リンク先ページに移動

## キャプチャフェーズでイベントをキャッチする場合
+ `onXxxx`属性を`onXxxxCapture`属性に変更
1. アラート表示(#parent run)
2. アラート表示(#my run)
3. アラート表示(#child run)
4. リンク先ページに移動

## 伝播の抑制
```
const handleChild = e => {
  e.stopPropagation()
  alert("#child run")
}
```

## イベントの既定動作をキャンセル
+ イベントに伴ってブラウザ上で発生する動作をキャンセルする
+ バブリングフェーズの場合, ブラウザ(window)に到達したタイミングでイベントが実行される

### 例
+ リンクのクリック -> 別ページに移動する
+ サブミットボタンを押す -> フォームの内容を送信する
+ テキストボックスでキー入力したら対応する文字が反映される

```
const handleChild = e => {
  e.preventDefault() // e.stopPropagation()ではない!
  alert("#child run")
}
```
1. アラート表示("#child run")
2. アラート表示("#my run")
3. アラート表示("#parent run")
4. なし

### キャンセルできないイベントも存在する
+ e.cancerableメンバでチェック

### イベントハンドラのオプションを設定
+ JS標準のaddEventListener()メソッドのオプションで調整

#### オプション
| オプション名 | 効果 | Reactに存在するか |
| :-- | :-- | :-- |
| capture | キャプチャフェーズで実行する | ◯ |
| once | 初回イベントのみハンドラを実行する | ✕ |
| passive | Passiveモードで実行する | ✕ |
+ `once`と`passive`は, Reactに存在しないので, イベントハンドラ内で`addEventListner()とremoveEventListner()`を使用して設定する

##### 例
```
import React, { useRef, useEffect } from 'react'
export default function OnceComp() {

  const handleClick = e => { ... }
  const divRefElem = useRef<ReactDivElement>(null)
  
  useEffect(() => {
    // コンポーネント起動時にリスナーを設定
    const div = divRefElem.current
    divRefElem?.addEventListner('onclick', handleClick, { once: true })
    
    return (() => {
      divRefElem?.removeListner('onclick', handleClick)
    })
  }

  return (
    <div id="my-target" rel={divRefElem} onClick={ e => handleClick() }>
      カスタムクリック(Once)
    </div>
  )
}   
```

## イベントハンドラを初回のみ実行する(addEventListerを使わない方法?)

```
import React, { useState } from 'React'

export default function EventOnce() {
  // クリック済みかチェックするフラグ
  const [clicked, setClicked] = useState(false)
  // 今日の運勢
  const [result, setResult] = useState('-')
  const handleClick = e => {
    // 未クリックの場合, 運勢を算出
    if (!clicked) {
      setResult(Math.floor(Math.random() * 100 + 1))
      setClicked(true)
    }
  }

  return (
    <>
      <button onClick={handleClick}>結果表示</button>
      <p>今日の運勢は, {result}点です.</p>
    </>
  )
}
```

## 非Passiveモードでイベントハンドラを設定する
+ ReactはデフォルトでPassiveモード
+ Passiveモード: ハンドラがpreventDefault()を呼び出さないことがわかっている場合でも, イベント結果がブラウザに反映されるために必ずpreventDefault()メソッドの可否判定をするモード
+ `wheel`イベントなど明らかにpreventDefault()を使わないとわかっている場合, Passiveモードは非効率で, スクロール反映が遅延する
+ ReactだとwheelイベントでpreventDefault()を呼ぶと必ずエラーになるので, 対策として, useRef, useEffect, addEventListener, removeEventListenerを用いる.

### 例: 非Passiveモードでwheelイベントを実行する
```
import React, { useRef, useEffect } from 'react'

export default function WheelEventWithNonPassiveComp() {
  const handleWheel = e => e.preventDefault()

  const divRefWheelElem = useRef(null)
  useEffect(() => {
    const divElem = divRefWheelElem.current
    divElem.addEventListener("wheel", handleWheel, { passive: false })
    
    return (() => {
      divElem.removeEventListener('wheel', handleWheel)
    })
  })

  return (
    <div ref={divRefWheelElem} className="box" onWheel={ handleWheel }>
      ホイール回しデモ
    </div>
  )
}
```
