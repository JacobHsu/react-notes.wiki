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



在 React 的 Strict Mode (嚴格模式) 下，「雙重掛載/卸載」（Double Mount/Unmount）是一項開發環境限定的特性。  
簡單來說，React 會故意執行兩次組件的掛載與卸載流程，目的是幫你檢查代碼中是否存在副作用（Side Effects）清理不乾淨的問題。  
嚴格模式下的雙重渲染只會在開發模式下發生，而不是在生產模式下。這有助於測試整體組件的渲染，特別是異步調用部分。  