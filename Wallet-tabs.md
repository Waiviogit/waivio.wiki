Wallet has 3 tabs: WAIV wallet, HIVE wallet, HIVE Engine wallet.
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

## Currency block HIVE Engine wallet
By default, user always has 4 currencies: SWAP.HIVE, SWAP.LTC, SWAP.BTC, SWAP.ETH. 

|||
|---|---|
|`NAME`|{token} ({userCurrency} {valueInUserCurrency}) Example: SWAP.HIVE (C$ 2.85)|
|`NOTE`|{token} Pegged|
|`AMOUNT`|{number} {token}|