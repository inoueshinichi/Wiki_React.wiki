# React Query ライブラリを利用する方法
+ (fetch API & useEffect) を (fetch API & React Query) でコードを簡略化

## 参考
+ 類似ライブラリ: axios
+ 

## インストール
+ `npm install react-query'

## React Query を使わない例

```
QueryFetch.jp

import {
  useEffect, useState
} from 'react'

const sleep = delay => new Promise(resolve => setTimeout(resolve, delay))

// Fetch API
const fetchWheather = async () => {
  await sleep(2000) // ダミーディレイ
  const res = await fetch(
    'https://api.openweathermap.org/data/2.5/weather?q=Tokyo&lang=ja&appid=XXXXXX')
}


export default function QueryFetch({ id }) {
  // info: 天気情報
  // loading: 読み込み中か
  // error: エラー情報
  const [data, setData] = useState(null)
  const [isLoading, setLoading] = useState(true)
  const [error, setError] = useState('')

  useEffect(() => {
    setLoading(true)
    fetchWeather()
          .then(result => setData(result))
          .catch(err => setError(err.message))
          .finally(() => setLoading(false))
  }, [])

  if (isLoading) {
    return <p>Loading...</p>
  }

  if (error) {
    return <p>Error: {error}</p>
  }

  return (
    <figure>
      <img src={`https://openweathermap.org/img/wh/${data?.weather?.[0]?.icon}.png`}
        alt={data?.weather?.[0]?.main} />

      <figcaption>{data?.weather?.[0]?.description}</figcaption>
    </figure>
  )
}
```

## React Query を用いる方法
```
QueryBasic.js

import { useQuery } from 'react-query'

const sleep = delay => new Promise(resolve => setTimeout(resolve, delay))

// Fetch API
const fetchWheather = async () => {
  await sleep(2000) // ダミーディレイ
  const res = await fetch(
    'https://api.openweathermap.org/data/2.5/weather?q=Tokyo&lang=ja&appid=XXXXXX')
  
  // 追加
  if (res.ok) {
    return res.json()
  }

  // 追加
  throw new Error(res.statusText)
}

export default function QueryFetch() {
  // 変更点
  const { data, isLoading, isError, error } = useQuery('weather', fetchWeather)
  if (isError) {
    return <p>Error: {error.message}</p>
  }

  return (
    <figure>
      <img src={`https://openweathermap.org/img/wh/${data?.weather?.[0]?.icon}.png`}
        alt={data?.weather?.[0]?.main} />

      <figcaption>{data?.weather?.[0]?.description}</figcaption>
    </figure>
  )
}
```

```
Index.js


import {
  QueryClient,
  QueryClientProvider
} from 'react-query'
import QueryFetch from './QueryBasic.js'


const cli = new QueryClient()
root.render(
  <QueryClientProvider client={cli}?
    <QueryFetch />
  </QueryClientProvider>
)
```