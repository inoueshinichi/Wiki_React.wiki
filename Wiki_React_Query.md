# React Query ライブラリを利用する方法

## 参考
+ axios ライブラリ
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