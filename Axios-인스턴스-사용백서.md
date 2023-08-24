![스크린샷 2023-08-25 오전 12 38 17](https://github.com/wanted-pre-onboarding-team-12th-7/pre-onboarding-12th-1-7/assets/44149596/5dbcb8fc-1973-4972-879a-153b5de173d2)


```
export const getTodosRequest = async (): Promise<TodoType[]> => {
  console.log('gettodorequest', localStorage.getItem('accessToken'))
  /**
   * AuthInstance.defaults.headers.common['Authorization'] = `Bearer ${localStorage.getItem(
    'accessToken'
      )}`
   * 
   */
  AuthInstance.interceptors.request.use((config) => {
    // 잘못된 방식 return {...config, Authorization: `Bearer ${localStorage.getItem('accessToken')}`}
    console.log(config)
    const authorizationString = `Bearer ${localStorage.getItem('accessToken')}`
    // 방법 1 const authorizationString = `Bearer ${localStorage.getItem('accessToken')}`
    // 방법2 config.headers.Authorization = authorizationString

    /**
     * 방법 3
     * return {
      ...config,
      headers: { ...config.headers, Authorization: authorizationString },
    } as typeof config
     * 
     * 
     */
    return {
      ...config,
      headers: { ...config.headers, Authorization: authorizationString },
    } as typeof config
  })


```


```
import axios from 'axios'

const BASE_URL = 'https://www.pre-onboarding-selection-task.shop/'

export const NoAuthInstance = axios.create({
  baseURL: BASE_URL,
  headers: { 'Content-Type': 'application/json' },
})

console.log('module axios', localStorage.getItem('accessToken'))

const createAuthInstance = () => {
  console.log('inside instance', localStorage.getItem('accessToken'))
  return axios.create({
    baseURL: BASE_URL,
    headers: {
      'Content-Type': 'application/json',
      Authorization: `Bearer ${localStorage.getItem('accessToken')}`,
    },
  })
}
export const AuthInstance = createAuthInstance()

```

Best Practice
```
export const Instance = axios.create({
  baseURL: BASE_URL,
  headers: { 'Content-Type': 'application/json' },
})

Instance.interceptors.request.use(function (config) {
  const token = localStorage.getItem('accessToken')

  if (token != null) config.headers.Authorization = `Bearer ${token}`

  return config
})
```