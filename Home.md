# reactjs.org

This repo contains the source code and documentation powering [reactjs.org](https://reactjs.org/).

reactjs /[zh-hant.reactjs.org](https://github.com/reactjs/zh-hant.reactjs.org)

function vs class
`class`花時間定義state注意生命週期還要防範this操作 `function` hook不用


[什麼是 useCallback？](https://www.greatfrontend.com/zh-CN/questions/quiz/what-is-the-usecallback-hook-in-react-and-when-should-it-be-used)
useCallback Hook 是一個 React Hook，它返回一個記憶化的回調函數，該函數僅在其中一個依賴項發生更改時才會更改。它對於通過防止不必要的函數重新創建來優化性能非常有用。


[什麼是 useMemo？](https://www.greatfrontend.com/zh-CN/questions/quiz/what-is-the-usememo-hook-in-react-and-when-should-it-be-used)
useMemo Hook 是一個內置的 React Hook，它允許您記憶函數的計算結果。 這意味著該函數僅在其依賴項之一發生更改時才會重新執行。 useMemo 的主要目的是通過防止不必要的重新計算來優化性能。

同樣處理依賴  差異 fucntion reference 與 value