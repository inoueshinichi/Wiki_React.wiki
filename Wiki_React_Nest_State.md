# ネスト構造のStateの状態更新方法
+ 

## 参考
+ 
+ 


## 基本
```
// ネスト構造の状態オブジェクト
const [form, setForm] = useState({
  name: 'TinyTank',
  address: {
    prefecture: 'Fukuoka',
    city: 'Unkown',
  }
})

// 第一階層の状態の更新ハンドラ
const handleForm = e => {
  setForm({
    ...form,
    [e.target.name]: e.target.value
  })
}

// 第二階層の状態の更新ハンドラ
const handleNestForm = e => {
  setForm({
    ...form,
    address: {
      ...form.address,
      [e.target.name]: e.target.value
    }
  })
}
```

## ネスト構造の状態を更新する便利ライブラリ Immer
+ `$ nom install use-immer`

```
import {
  useImmer
} from 'use-immer'

export default function StateNestImmer() {
  const [form, setForm] = useImmer({
    name: 'TinyTank',
    address: {
      prefecture: 'Fukuoka',
      city: 'Unkown',
    }
  })

  // 第一階層の状態の更新ハンドラ
  const handleForm = e => {
    setForm(form => { form[e.target.name] = e.target.value })
  }

  // 第二階層の状態の更新ハンドラ
  const handleNestForm = e => {
    setForm(form => { form, address[e.target.name] = e.target.value })
  }

  ...

  return ...
}
```

## 動的に階層を特定して状態を更新する (ベストプラクティス?)
```
import {
  useImmer
} from 'use-immer'

export default function NestStateFormDynamicImmer() {
  const handleNest = e => {
    // オブジェクトのkeyが「.」で分解できることが前提
    const ns = e.target.name.split('.')
    setForm(form => {
      // 階層に応じて代入先を切り替える
      if (ns.length === 1) {
        form[ns[0]] = e.target.value
      } else if (ns.length === 2) {
        form[ns[0]][ns[1]] = e.target.value
      } else if (...) {
        ...
      }
   })

   return (
     <form>
       <div>
         <label htmlFor="name">名前:</label>
         <input id="name" name="name" type="text" onChange={handleNest} value={form.name} />
       </div>
       <div>
         <label htmlFor="prefecture">住所:</label>
         <input id="prefecture" name="address.prefecture" type="text" onChange={handleNest} value={form.address.prefecture} />
       </div>
     </form>
  )
}
        
```