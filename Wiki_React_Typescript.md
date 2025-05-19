# ReactのTypescriptによる型

## タプル型
+ TS固有
+ JSとしては配列[]の一種

## Map型
+ `{ [index: string]: number }` or `Map<string, number>`

## プリミティブなTS固有の型
+ void
+ any (何でもOK)
+ never (ありえない. 例外送出時の関数の戻り値など)
+ unknown 不明. プロパティへの代入OK. プロパティへの参照NG. 型ガード `if (typeof 変数 === 型)でtrueの場合, プロパティへの参照OK.

## Union
+ string | null | number
+ e.g. `let list: (string | number)[] = ["TinyTank", 35, "male"]`

## 非null許容型
+ `let msg: string = null // x`

## null許容型
+ `let msg: string | null = null or undefined // ○`

## ジェネリック
+ `let list: Array<string> = ['react', 'vue', 'angular']`
+ `let s: new Set<number>([1,2,3])`
+ `let m: new Map<string, number>(['react', 1], ['vue', 2])`

## 型エイリアス
+ type 型名 = 型定義
```
type BookType = {
  title: string,
  price: number,
  download: boolean
}

let b: BookType = {
  title: '速習React',
  price: 500,
  download: true
}
```

## インターフェース
+ interfaceは, extendsで拡張できる
+ 宣言できる型に制限がある. NG: 共用体型(Union or | )

## 型アサーション
+ getElementById()の戻り値は, Element | null 型
+ createRoot()の引数は, Element | DocumentFragment型
+ HTMLElement型はElement型の派生型
```
const root = ReactDOM.createRoot(document.getElementById('root') as HTMLElement)
```
### as以外のキャスト方法
+ アングルブラケット記法
+ `<HTMLElement>document.getElementById('root')`
+ *.tsxファイルはアングルブラケット構文が使えない!!!

## ReactのTypeScript型関数
+ Portal<T> : オリジナルのTのすべてのプロパティに?をつける(任意型)
+ ReadOnly<T> : オリジナルのTのすべてのプロパティを読み取り専用とする
+ Record<K,T> : K型で指定されたプロパティで、値がT型のオブジェクトを生成する
+ Exclude<T,U> : 共用体型TからUを除外する
+ Extract<T,U> : 共用体型T,Uに共通する型を抽出する
+ NodeNullable<T> : 共用体型Tからnull, undefinedを除外する
+ Parameters<T>: 共用体型Tから引数の型を抽出する
+ ReturnType<T>: 関数型Tから戻り値の型を抽出する

## tsconfig.jsの設定と効果
### トップレベルプロパティ
+ files : トランスパイル対象のファイル群 (絶対/相対パス両方OK)
+ include : トランスパイル対象のファイルパターン (globライク)
+ exclude : トランスパイル対象外のファイルパターン (globライク)
+ compilerOptions : トランスパイルの動作

#### globライクのワイルドカード
| ワイルドカード | 概要 |
| :-- | :-- |
| * | 0個以上の文字にマッチ |
| ? | 1文字以上の文字にマッチ |
| **/ | 任意のサブフォルダに再帰マッチ |

#### compilerOptions
##### 基本
+ target : 変換結果のJSバージョン(es3, es5, es2015 ~ 2022, esnext)など
+ lib : トランスパイル時に利用するライブラリ (es2015 ~ 2020, esnext, dom)など
+ allowJS : *.jsファイルのインポートを許可するか
+ noEmit : trueでコンパイル結果を出力しない
+ jsx : *.tsxをトランスパイルする歳の出力形式(preserve, react, react-jsx)など

##### モジュール
+ paths : モジュールの検索先
+ module : JSモジュールの形式(none, commonjs, amd, system, umd, esnext, nodenext)など
+ moduleResolution : モジュールの解決方法(node, nodenext, classic)など
+ resolveJsonModule : *.jsonファイルのインポートを許可するか
+ isolateModules : モジュールを個々に処理する際, 解決できない場合、警告を発するか

##### 解釈
+ skipLibCheck : 型定義ファイルのチェックをスキップするか
+ esModuleInterop : ECMAScriptとCommonJSモジュールの相互運用を可能にするか
+ allowSyntheticDefaultImports : デフォルトのexport記述なしでもデフォルトimportの記述を可能にするか
+ forceConsistentCasingInFileNames : ファイルパスの大文字/小文字を区別するか

##### チェック
+ strict : 厳密なチェックを有効にする
+ noImplicitAny : 暗黙的なAny型をエラーとするか
+ strictNullChecks : null / undefined を禁止するか
+ noFallthroughCaseInSwitch : switch文でbreak忘れを検出するか
