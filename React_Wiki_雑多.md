# React Wiki 雑多メモ
+
+

## 参考
+
+


## 条件分岐でReact要素を出力
```
// 三項演算子
back.download ? <Download /> : null

// && or || 演算子
true && <Download />
false || <Download />
```

## CSSスタイルシート(style属性)を選択的に適用する
```
import './SelectStyle.css'

export default function SelectStyle({ mode }) {
  return (
    // mode属性に応じてスタイルを切り替え
    <div className={ `box ${mode == 'light' ? 'light' : 'dark' }` }>
      Hello World!
    </div>
  )
}

// SelectStyle.css

.box {
...
}

.light {
...
}

.dark {
...
}
```
+ 固定スタイルと選択スタイルが混在している
+ 選択すべきスタイルが多岐にわたる
+ 課題: `{...}`式が複雑になりやすい
+ classnamesライブラリのススメ

## classnamesライブラリ
+ `$ npm install classnames`

```
import './css/SelectStyle.css'
import cn from 'classnames'

export default function SelectStyle({ mode }) {
  return (
    <div className={ cn('box', mode == 'light' ? 'light' : 'dark') }>
      Hello classnames
    </div>
  )
}
```
