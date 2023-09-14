# swap

```
  const {  currencies, } = useDerivedSwapInfo()
```

sushiswap-interface/src/state/swap/hooks.ts

```
import { useCurrency } from 'app/hooks/Tokens'
  const inputCurrency = useCurrency(inputCurrencyId)
```

hooks/Tokens.ts

```
  const token = useToken(useNative ? undefined : currencyId)
  return useNative ? native : token

export function useToken(
   const tokens = useAllTokens()
   const token: Token | undefined = address ? tokens[address] : undefined

import { useCombinedActiveList } from 'app/state/lists/hooks'
export function useAllTokens(): { [address: string]: Token } {
  const allTokens = useCombinedActiveList()
  return useTokensFromMap(allTokens, true)
}
```

app/state/lists/hooks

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