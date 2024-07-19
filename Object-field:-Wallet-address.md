Main modal windows details [Add update object modal window. Main template](https://github.com/Waiviogit/waivio/wiki/Add-update-object-modal-window.-Main-template)

**Wallet address** - this field is used to add a wallet address to an object. 

Field applicable for the following object types: business, person, restaurant, place, company, organization, and app.
It is placed as the last item in the About block.

![image](https://github.com/user-attachments/assets/e3c0aea4-f363-471b-8274-8982535847de)

## Modal Window
Elements description:

`TITLE`: optional field to add custom text-title for wallet display. Default title: {Cryptocurrency}: {walletValue}
- Label: Title
- Placeholder: Title (optional)

`Cryptocurrency`: dropdown to choose cryptocurrency: <ul><li>BTC - type Bitcoin (BTC) wallet address;</li><li>LTC - type Litecoin (LTC) wallet address;</li><li>ETH - type Ethereum (ETH) wallet addres;</li><li>LBTC - type Lightning Bitcoin (LBTC) wallet address;</li><li>HIVE - search hive user account;</li><li>HBD - search hive user account;</li><li>WAIV - search hive user account.</li></ul>

`Address`: field to enter a public wallet address. Placeholder: Enter address. It will appear if the user selects a cryptocurrency other than HIVE, HBD, WAIV.

OR

`Users`: search by user. It will be displayed if the user chooses HIVE, WAIV, HBD.

`SEARCH`: search by users.

`NOTE`: "Assign a user to delegate exclusive administrative rights limited to the site(s) where you hold ownership or administrator status."

![image](https://github.com/user-attachments/assets/f8843cd5-b59f-4655-964d-f1a6ee2eef9e)

![image](https://github.com/user-attachments/assets/d08222d9-5547-423e-85ab-f6e9aabffbac)



## Post-update
Template: {user} added walletAddress ({language}): cryptocurrency: {cryptocurrency}, address: {addressOrUsername}.

Example: @wiv01 added walletAddress (English): cryptocurrency: WAIV, address: new-way.

![image](https://github.com/user-attachments/assets/55daa538-57ea-48f4-b3dc-12cf26a3a47b)

## View
The wallet address appears as a link. After clicking on the link, a modal window will appear.

For BTC, LTC, ETH, and LBTC, a QR code will be displayed without an amount.

For HIVE and HBD, the Hive-QR code library is used, and the QR code will be displayed only after an amount is added.

For WAIV, there is a link to a user profile.

### Modal window
Elements description:
`TITLE`: Cryptocurrency name.

`CLOSE`: Cross button to close modal window.

`ADDRESS`: Blocked field with the address or username. Label: Address.

`COPY`: Button to copy address field value.

`AMOUNT`: Field to enter amount. 
- Label: Amount. 
- Placeholder: Enter amount.

`EST_VALUE`: "Estimated transaction value: {amount} {currency}". Text that displays the estimated amount in fiat currency. 

`QR_CODE`: QR code of the address value. For HIVE and HBD, it is a link to Keychain for the transaction operation.

![image](https://github.com/user-attachments/assets/8064e405-1fb5-466a-b3c9-d580325c8e5a)

![image](https://github.com/user-attachments/assets/f30f1c80-4def-4928-9b24-8017d14d2860)


## Reviews
Business object post feed includes posts that mention the Hive account specified in the Hive or HBD wallet address field.
![image](https://github.com/user-attachments/assets/cddd0313-1efe-4470-88a9-ca7df95419d3)


## Additional information
- [object field / wallet address] add a new field wallet address to business, person, restaurant, place, company, organization, app object types [#6493](https://github.com/Waiviogit/waivio/issues/6493)
- [wallet address / hive, hbd] add qr-code for hive, hbd wallet address [#6606](https://github.com/Waiviogit/waivio/issues/6606)
- Fix wallet address qr-code modal window [#6747](https://github.com/Waiviogit/waivio/issues/6747)
- [business / posts] Business object post feed should include posts that mention the Hive account specified in the Hive or HBD wallet address field. [#6767](https://github.com/Waiviogit/waivio/issues/6767)


