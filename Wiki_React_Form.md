# ReactによるForm作成
+ React Hook Form ライブラリを使う

## 参考
+ 
+ 

## インストール方法
+ `npm install react-hook-form`

## React Hook Formの基本
```
import { useForm } from 'react-hook-form'

export default function FormBasic() {
  // 既定値
  const defaultValues = {
    name: 'TinyTank',
    email: 'tiny.tank@example.com',
    gender: 'male',
    memo: '',
  }
  
  // フォーム初期化
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm({ defaultValues })

  const onsubmit = data => console.log(data)
  const onerror = err => console.log(err)
  return(
    <form onSubmit={ handleSubmit(onsubmit, onerror)} noValidate>
      { /* 検証ルールなどをフォームに紐づけ */ }
      <div>
        <label htmlFor="name">名前:</label><br/>
        <input id="name" type="text"
          { ...register(
            'name', {
              required: '名前は必須入力です.',
              maxLength: { 
                value: 20,
                message: "名前は20文字以内にしてください.",
              },
            })
          }/>
        <div>{ errors.name?.message }</div>
      </div>
      <div>
        <label htmlFor="gender">性別:
          <input type="radio" value="male"
            { ...register(
              'gender', {
                required: "性別は必須です"
              })
            }/>男性
        </label>
        <label>
          <input type="radio" value="femail"
            { ...register(
              'gender', {
                required: "性別は必須です"
              })
            }/>女性
        </label>
        <div>{ errors.gender?.message }</div>
      </div>
      <label htmlFor="email">メールアドレス</label><br/>
      <input id="email" type="email"
        { ...register(
          'email', {
            required: "メールアドレスは必須です",
            pattern: {
              value: /([a-z\d+\-.]+)@([a-z\d-]+(?:\.[a-z]+)*)/i,
              message: 'メールアドレスの形式が違います",
            },
          })
        }/>
      <div>{ errors.email?.message }</div>
    
      <div>
        <label htmlFor="memo">備考:</label><br />
          <textarea id="memo"
            { ...register(
              'memo', {
                required: "備考欄は必須です",
                minLength: {
                  value: 10,
                  message: "10文字以上入力してください",
                },
              })
            }/>
          <div>{ errors.memo?.message }</div>
      </div>
      <div>
        <button type="submit">送信</button>
      </div>
    </form>
  )
}     
```

## register関数の戻り値
+ 下記は固定
```
{
  onChange: *,
  onBlur: *,
  ref: *,
  name: *,
}
```

```
<input type="radio", value="female"
  { ...register('gender', {...} }/>
↓ 等価
const { onChange, onBlue, ref, name } = register('gender', {...})
<input type="radio" value="female"
  onChange={ onChange } onBlue={ onBlur } ref={ ref } name={ 'female' }
/>
```

## 検証結果を参照するerrorsオブジェクト
+ 検証の可否(true/false)は, useForm関数から取り出したerrorsオブジェクトを参照することで取り出せる.
```
errors
     |- フィールド名
     |            |- type ... 検証の種類
                  |- ref ... 対象DOMへの参照
                  |- message
```
+ エラーの有無だけを確認するだけであれば, `errors.フィールド名`の参照だけでOK
+ エラーなしの場合, `errors.フィールド名`の参照結果は`null`になる
+ エラーありでmessageを見る場合, `errors.フィールド名?.message`を参照する

## サブミット時に処理するhandleSubmit関数
+ `handleSubmit(onsubmit [, onerrors])`
+ onsubmit: 検証成功時実行
+ onerrors: 失敗時実行
+ onsubmit, onerrorsの引数: `onsubmit(data, e), onerrors(data, e)`
+ data: `{ フィールド名: 値, ... }`
+ e: Errorオブジェクト

## 独自の検証ルールを実装する
+ register関数に渡すoptionオブジェクトのvalidateプロパティ(オブジェクト)で独自の検証ルールを実装できる

```
<label htmlFor="memo">備考:</label><br />
<textarea id="memo", { ...register("memo",
  { required: "備考は必須です",
    ...,
    validate: {
      ng: (value, formValues) => {
        // 不適切ワードを準備
        const ngs = ['暴力', '死', 'グロ']
        for (const ng of ngs) {
          if (value.includes(ng)) {
            return "備考にNGワードが含まれています"
          }
        }
        return true /// (A)
     }
   },
 })
}/>
```
+ rule(value, formValues)
+ `ルール`(`対象フィールドの入力値`,`フォーム全体の入力値`)
+ 検証メッセージを必要としない場合, つまり検証失敗という事実のみ検出できればよいのであれば, (A)で単にfalseを返す.

### 検証ライブラリYup
+ https://github.com/jquense/yup

#### インストール
+ `npm install @hookform/resolversyup`

```
import { yupResolver } from '@hookform/resolvers/yup'
import * as yup from 'yup'

const schema = yup.object({...})
...
const { register, handleSubmit, formState: { errors } } = useForm(
  {
    ...
    resolver: yupResolver(schema) // ルール追加 yup.addMethod(●, '●', function {})
  }



YupJPErrorMessage.js

// Yupのエラーメッセージの日本語化
import * as yup from 'yup'
const jpLocale = { ... } // エラーメッセージ情報を定義
yup.setLocale(jpLocale) // 設定
export default yup // エクスポート

```

## フォームの状態に応じてフォームの表示を制御する方法
+ formStateオブジェクトの参照でフォームの状態を検知できる

### formStateオブジェクトの中身
+ isDirty
+ dirtyFields
+ touchedFields
+ isSubmitted
+ isSubmitSuccessful
+ isSubmitting
+ isLoading
+ submitCount
+ isValid
+ isValidating
+ errors

```
// 検証に成功した場合だけ有効になる送信ボタンの実装

const { register, handleSubmit, formState: { errors, isDirty, isValid } } = useForm({...})
...
return (
  <form ...>
    ...
    <button type="submit" disabled={ !isDirty || !isValid }>送信</button>
  </form>
)
```

```
// フォーム処理をしている間は, その値のメッセージを表示する

const { register, handleSubmit, formState: { errors, isDirty, isValid, isSubmitting } } = useForm({...})

const onsubmit = data => {
  return new Promise(reolve => {
    setTimeout(() => {
      resolve()
      console.log(data)
    }, 4000)
  })
}

...

return (
  <form>
    ...
    <button type="submit" disabled={ !isDirty || !isValid || isSubmitting }>送信</button>
  </form>
  { isSubmitting && <div>...送信中...</div> }
)
```

# 非制御コンポーネントのフォーム
+ 対象のタグは`<input>`タグ
+ defaultValue: 初期値
+ defaultChecked: 初期チェックON
```
<input type="checkbox" defaultChecked/>
<textarea defaultValue="..."/>
<select defaultValue="..."/>
```
```
<form>
  <fieldset>
  <legend>...</legend>
  <input type="radio" checked={ form.■ == ▲ }/>
  ...
  </fieldset>
</form>
```

## ファイル入力ボックスは常に非制御コンポーネント
```
const file = useRef(null)
function show() {
  const fs = file.current.files
  for (const f of fs) {
    console.log(`ファイル名: ${f.name}`)
    console.log(`種類: ${f.type}`)
    console.log(`サイズ: ${Math.trunc(f.size/1024}kB`)
  }

  return (
    <form>
      <input type="file" ref={file} multiple/>
    </form>
  }
}
```