Wallet has 3 tabs: WAIV wallet, HIVE wallet, HIVE Engine wallet.

- [Currency block WAIV](https://github.com/Waiviogit/waivio/wiki/Wallet-tabs#currency-block-waiv)

- [Currency block HIVE](https://github.com/Waiviogit/waivio/wiki/Wallet-tabs#currency-block-hive)

- [Currency block HIVE Engine](https://github.com/Waiviogit/waivio/wiki/Wallet-tabs#currency-block-hive-engine)

- [Account history for hive engine](https://github.com/Waiviogit/waivio/wiki/Wallet-tabs#account-history-for-hive-engine)


## Currency block WAIV
|||
|---|---|
|`NAME`|WAIV|
|`NOTE`|Liquid WAIV tokens|
|`AMOUNT`|{number} WAIV|
|`NAME_POWER`|WAIV Power|
|`NOTE_POWER`|Staked WAIV tokens|
|`AMOUNT_POWER`|{mainSum} - {powerDownSum} ({delegationSum}) WP|
|||
|`VALUE`|Est. Account Value {number} {userCurrency (USD or CAD or ...)}|
|`CHECKBOX`|checkbox "Show author and curators rewards", if checkbox is active we show additional messages with types: "comments_curationReward", "comments_authorReward", "comments_beneficiaryReward"|

## Currency block HIVE
|||
|---|---|
|`NAME`|Hive|
|`NOTE`|Liquid HIVE tokens|
|`AMOUNT`|{number} Hive|
|`NAME_POWER`|Hive Power|
|`NOTE_POWER`|Staked HIVE tokens|
|`AMOUNT_POWER`|{mainSum} - {powerDownSum} ({delegationSum}) HP|
|`NAME_HBD`|Hive Backed Dollar|
|`NOTE_HBD`|A stable coin pegged to USD|
|`AMOUNT_HBD`| {number} HBD|
|`SAVING`|Saving|
|`AMOUNT_SAVING`|{number} HIVE, {number} HBD|
|`VALUE`|Est. Account Value {number} {userCurrency (USD or CAD or ...)}|
|`LINK`|"Advanced report" link to page with report|

## Currency block HIVE Engine
By default, user always has 4 currencies: SWAP.HIVE, SWAP.LTC, SWAP.BTC, SWAP.ETH. 
After 4 default, other tokens that the user has will be displayed (balance > 0)

|||
|---|---|
|`NAME`|{token} ({userCurrency} {valueInUserCurrency}) Example: SWAP.HIVE (C$ 2.85)|
|`NOTE`|{token} Pegged|
|`AMOUNT`|{number} {token}|

## Account history for hive engine:
|Operation| Text| Quantity|
|--|---|---|
|`tokens_delegate`|Delegated to <br>Delegation from|yes|
|`tokens_undelegateStart`|Undelegated started from <br>Undelegated started to|yes|
|`tokens_undelegateDone`|Undelegated completed|yes|
|`market_placeOrder`|orderType: "marketSell" <br>orderType: "marketBuy" <br>Limit order to marketSell <br>Limit order to marketBuy|no|
|`market_placeOrder`|orderType: "sell" <br>orderType: "buy" <br>Limit order to sell <br>Limit order to buy|yes (black)|
|`market_sell`|Sold WAIV to|yes|
|`market_buy`|Bought WAIV from|yes|
|`market_cancel`|Cancel order to sell|yes (black)|
|`tokens_transfer`|Transferred to <br>Received from (yes)|
|`marketpools_swapTokens`|Swap <br> Example: Swap -1 SWAP.HIVE + 1 WAIV|yes2|
|`tokens_stake`|Powered up |yes (black)|
|`tokens_unstakeStart`|Started power down|yes (black)|
|`tokens_cancelUnstake`|Canceled power down|yes (black)|
|`airdrops_newAirdrop`|Airdrop|yes|
|`comments_curationReward`|Curator rewards (post)|yes|
|`comments_authorReward`|Author rewards (post)|yes|
|`comments_beneficiaryReward`|Curator rewards (comment)|yes|
|`mining_lottery`|Mining rewards|yes|
|`hivepegged_buy`|Deposit|yes|
|`hivepegged_withdraw`|Withdraw|yes|
|`tokens_issue`|Mining rewards |yes|
|`createDepositRecord`|Deposit instruction|n|
|`market_expire`||
|`market_sellRemaining`||
|`market_close`||
|`market_buyRemaining`||
|`tokens_create`||
|`tokens_transferToContract`||
|`tokens_transferFromContract`||
|`tokens_updatePrecision`||
|`tokens_updateUrl`||
|`tokens_updateMetadata`||
|`tokens_transferOwnership`||
|`tokens_enableStaking`||
|`tokens_enableDelegation`||
|`tokens_transferFee`||
|`witnesses_proposeRound`||

** exports.HISTORY_API_OPS 
