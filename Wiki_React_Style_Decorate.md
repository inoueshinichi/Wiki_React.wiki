# スタイルをコンポーネントに適用する方法
+ デコレータパターン

## 参考
+ 
+ 

## コンポーネント以下のコンテンツをテンプレートに反映させる
+ スタイル用コンポーネントの{children}にコンテンツを埋め込む
+ {children}の実態はJSX要素の配列

```
export default function StyledPanel({children}) {
  return (
    <div style={{
      margin: 50,
      padding: 20,
      border: '1px solid #000',
      width: 'fit-content',
      boxShadow: '10px 5px 5px #999',
      backgroundColor: '#fff'
    }}>
      {children}
    </div>
  )
}

<StyledPanel>
  <p>メンバー募集!</p>
  <p>ようこそ!</p>
</StyledPannel>

```

## propsを用いて複数のJSX要素をテンプレートに渡す
+ {children}ではなく, 個別のpropsを利用する

```
export default function TitledPanel({title, body}) {
  return (
    <div style={{
      margin: 50,
      padding: 5,
      border: '1px solid #000',
      width: 'fit-content',
      boxShadow: '10px 5px 5px #999',
      backgroundColor: '#fff'
    }}>
      {title}
      <hr />
      {body}
    </div>
  )
}

<TitledPanel 
  title={<p>メンバー募集!</p>}
  body={<p>ようこそ!</p>}
</TitledPanel>
```

## childrenからkey属性をキーに目的の要素を取り出して個別に適用する方法
+ children.find()関数を使用する.
+ 呼び出し側でkey属性を指定する.

```
export default function TitledPanel({children}) {
  // key属性がtitle/bodyである要素を取得
  const title = children.find(elem => elem.key == 'title')
  const body = children.find(elem => elem.key == 'body')

  return (
    <div style={{
      margin:50,
      padding: 5,
      border: '1px solid #000',
      width: 'fit-content',
      boxShadow: '10px 5px 5px #999',
      backgroundColor: '#fff'
   }}>
     {title}
     <hr />
     {body}
   </div>
  )
}

<TitledPanel>
  <p key="title">メンバー募集!</p>
  <p key="body">ようこそ</p>
</TitledPanel>
```