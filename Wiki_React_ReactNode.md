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

## 