# ReactNodeの相関図
```
[ReactNode] --- [ReactChild] --- [ReactElement]
             |                |- [ReactText] --- [string]
             |                                |- [number]
             |
             | --- [ReactFragment] --- [ ReactNode[] ]
             |                      |- [ {} ]
             | --- [ReactPortal]
             |
             | --- [boolean]
             |
             | --- [ null / undefined ]
```

## ReactElement型
+ ReactElementはJSのオブジェクト
```
interface ReactElement<P=any, 
                       T extends string | 
                       JSXElementConstructor<any> = string | 
                       JSXElementConstructor<any>> {
  type: T
  props: P
  key: Key | null
}
```

## ReactText型
```
type ReactText = string | number
```

## ReactChild型
```
type = ReactChild = ReactElement | ReactText
```

## ReactFragment型
+ ReactNode型の配列 or {}
```
interface ReactNodeArray extends Array<ReactNode> {}
type ReactFragment = ReactNodeArray | {}
```

## ReactPortal型
+ ポータルで利用する型
```
interface ReactPortal extends ReactElement {
  key: Key | null
  children: ReactNode
}
```

## ReactのTypeScript型関数
+ Portal<T> : オリジナルのTのすべてのプロパティに?をつける(任意型)
+ ReadOnly<T> : オリジナルのTのすべてのプロパティを読み取り専用とする
+ Record<K,T> : K型で指定されたプロパティで、値がT型のオブジェクトを生成する
+ Exclude<T,U> : 共用体型TからUを除外する
+ Extract<T,U> : 共用体型T,Uに共通する型を抽出する
+ NodeNullable<T> : 共用体型Tからnull, undefinedを除外する
+ Parameters<T>: 共用体型Tから引数の型を抽出する
+ ReturnType<T>: 関数型Tから戻り値の型を抽出する

