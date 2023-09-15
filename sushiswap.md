# swap

currencies
```
import {  useDerivedSwapInfo, } from 'app/state/swap/hooks'
  const {  currencies, } = useDerivedSwapInfo()

  <SwapAssetPanel
    currency={currencies[Field.INPUT]}
```

sushiswap-interface/src/state/swap/hooks.ts

useDerivedSwapInfo
```
import { useCurrency } from 'app/hooks/Tokens'
export function useDerivedSwapInfo(): {
  const inputCurrency = useCurrency(inputCurrencyId)

  const currencies: { [field in Field]?: Currency } = {
    [Field.INPUT]: inputCurrency ?? undefined,
    [Field.OUTPUT]: outputCurrency ?? undefined,
  }

  return {
    currencies,
```

src/hooks/Tokens.ts

```
export function useCurrency(
  const token = useToken(useNative ? undefined : currencyId)
  return token

export function useToken(
   const tokens = useAllTokens()
   const token: Token | undefined = address ? tokens[address] : undefined

import { useCombinedActiveList } from 'app/state/lists/hooks'
export function useAllTokens(): { [address: string]: Token } {
  const allTokens = useCombinedActiveList()
  return useTokensFromMap(allTokens, true)
}
```

src/state/lists/hooks

```
export function useCombinedActiveList(): TokenAddressMap {
  const activeListUrls = useActiveListUrls()
  const activeTokens = useCombinedTokenMapFromUrls(activeListUrls)
  return activeTokens
}

function useCombinedTokenMapFromUrls(urls: string[] | undefined): TokenAddressMap {
  const lists = useAllLists()

export function useAllLists(): AppState['lists']['byUrl'] {
  return useAppSelector((state) => state.lists.byUrl)
}
```

state/lists/reducer.ts

```
DEFAULT_LIST_OF_LISTS } from '../../config/token-lists'
export const initialState: ListsState = {
 byUrl: {
   ...DEFAULT_LIST_OF_LISTS.reduce
```


config/token-lists.ts

```
const SUSHI_LIST = 'https://token-list.sushi.com'
const DEFAULT_LIST_OF_LISTS_TO_DISPLAY: string[] = [
  SUSHI_LIST,

export const DEFAULT_LIST_OF_LISTS: string[] = [
  ...DEFAULT_LIST_OF_LISTS_TO_DISPLAY,
```

## swap button

```
import { useSwapActionHandlers } from 'app/state/swap/hooks'
const { onSwitchTokens } = useSwapActionHandlers()
onSwitchTokens()
```

src/state/swap/hooks.ts

```
  const onSwitchTokens = useCallback(() => {
    router.replace({
      pathname: window.location.pathname,
      query: { ...router.query, inputCurrency: outputCurrencyId, outputCurrency: inputCurrencyId },
    })
    dispatch(switchCurrencies())

  return {
    onSwitchTokens,
```
src/state/swap/reducer.ts

```js
createReducer
  builder
    .addCase(switchCurrencies, (state) => {
      return {
        ...state,
        independentField: state.independentField === Field.INPUT ? Field.OUTPUT : Field.INPUT,
        [Field.INPUT]: { currencyId: state[Field.OUTPUT].currencyId },
        [Field.OUTPUT]: { currencyId: state[Field.INPUT].currencyId },
      }
    })
```