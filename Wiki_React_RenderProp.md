# レンダープロップ
+ 呼び出し側から描画コンテンツを下位コンポーネントに埋め込む

## 参考
+ 
+ 

## 描画用関数本体を下位コンポーネントに渡す
```
export default ListTemplate({src, render}) {
  return (
    <dl>
      {% elemは下位コンポーネントで定義されている %}
      {src.map(elem => (
        <React.Fragment key={elem.isbn}>
          {render(elem)}
        </React.Fragment>
       ))}
    </dl>
  )
}

<ListTemplate src={books} render={
  elem => (
    <>
      <dt>
        <a href={...}>{elem.title} ({elem.price}円)</a>
      </dt>
      </>
  )}
/>
```

## 