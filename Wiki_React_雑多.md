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

## props.childenプロパティ
+ 呼び出し元要素の配下のすべてのJSX要素を取得できる.
+ props.childrenはJSX要素の配列.
+ Reactでは複数の子要素を区別するための仕組みを標準でもたない.

### props.childrenを下位コンポーネント内から取得する方法
#### 1. Propsを使う
```
export default function TitledPanel({ title, body }) {
  return (
    ~
    { title }
    <hr/>
    { body }
  )
}

// 基本的
root.render(<TitledPanel 
  title= {
    <p>野球部</p>
  }
  body={
    <p>部員募集中!</>
  } ></TitledPanel>
)
```

#### 2. childrenから目的のJSX要素を取り出す
```
export default function TitledPanel({ children }) {
  // key属性がtitle/bodyであるJSX要素を取得
  const title = children.find(elem => elem.key == 'title')
  const body = children.find(elem => elem.key == 'body')

  return (
    <div style={{
      margin: 50,
      padding: 5,
      border: '1px solid #0000',
      width: 'fit-content',
      boxShadow: '10px 5px 5px #9999',
      backgroundColor: '#ffff'
    }}>
      { title }
      <hr/>
      { body }
  )
}

root.render(
  <TitledPanel>
    <p key="title">タイトル</p>
    <p key="body">ボディ</p>
  </TitledPanel>
)
```

#### 3. 関数オブジェクト(アロー関数)を配下コンポーネントに渡して抽出
+ 宣言的コーディング
+ props.childrenプロパティが表すコンテンツはあくまで、呼び出し元スコープなので、
+ コンポーネント配下の情報には, アクセスできない. そこで, childrenに関数オブジェクトを渡す
```
export default function ListTemplate({ src, children }) {
  return (
    <dl>
      { src.map(elem => (
        <React.Fragment key={elem.isbn}>
          { children(elem) }
        </React.Fragment>
        )
  )}
  </dl>
  )
}

root.render(<ListTemplate src={ books }>
  { (elem) => {
    <>
      <dt>
        <a href={'https://wings.msn.to/books/${elem.isbn}/${elem.isbn}.jpg'}>
          { elem.title } ({ elem.price}円)
        </a>
      </dt>
      <dd> { elem.summary } </dd>
    </>
  }}
  </ListTemplate>
)
```
