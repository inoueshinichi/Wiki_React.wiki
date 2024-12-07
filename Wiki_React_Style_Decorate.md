# スタイルをコンポーネントに適用する方法
+ スタイルデコレータパターン

## 参考
+ 
+ 

## コンポーネントは以下のコンテンツをテンプレートに反映させる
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
