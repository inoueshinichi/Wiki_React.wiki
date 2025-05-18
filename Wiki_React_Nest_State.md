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

