# html-react-parserの基本
+ Html要素からReact要素を作成するライブラリ
+

## 参考
+
+

## インストール
+ `$ npm install html-react-parser`

## 利用例
```
import parse from "html-react-parser";
const reactElements: React.ReactElement[] = parse(htmlStr);
```

## 特定のHTML要素をカスタムReact要素に変換する
+ parse関数の第二引数にoptionsオブジェクトを指定

```
import parse, { domToReact } from "html-react-parser";
const options = {
  replace: ({ attributes, children}) => {
    if (!attributes) return;
    if (attributes.id === 'your_id') {
      return <MyCustomComp>{domToReact(children, options)}</MyCustomComp>>;
    }
};
const reactElements: React.Element[] = parse(htmlStr, options);
