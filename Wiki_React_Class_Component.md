# クラス構文におけるReactの基本

## 参考
+
+

## ライフサイクル
```
/* コンポーネント生成とマウント */
1. constructor(props)
2. componentWillMount() : 仮想DOMへのマウントの直前
3. render()
4. componentDidMount() : 仮想DOMへのマウントの直後
            ↓
/* コンポーネントの状態変化 */
1. componentWillReceiveProps(nextProps) : コンポーネントプロパティが変更された時
2. shouldComponentUpdate(nextProps, nextState) : コンポーネントの外観を変更して良いか判断する時
3. componentWillUpdate()
4. render()
5. componentDidUpdate()
            ↓
/* コンポーネントの破棄とアンマウント */
1. componentWillUnmount() : 仮想DOMからアンマウントする直前
```

