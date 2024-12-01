# Reactで利用できるイベント

## 参考
+ 
+ 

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
