Guest setting - the page for setting up the connection of the account with the hive account and email for withdrawal.

|||
|------|------|
|`TITLE`|Guests Account Settings|
|**HIVE_BLOCK**|linking a hive-account|
|`TITLE`|Linked Hive account|
|`DESCRIPTION`|Registered Hive account becomes the recipient for all your author rewards, other rewards, and your transfers.|
|`LINK`|"Link your Hive account" link to open "Link Hive account" modal window |
|**WITHDRAWAL**| linking the mail to which confirmation will come for withdrawal **(now you do not need to bind mail for output)**|
|`TITLE`|Withdrawal confirmations|
|`DESCRIPTION`|All withdrawal requests must be confirmed by e-mail.|
|`EMAIL`|"Register email" link to "Blocktrades.us exchange request" modal window |

![2021-09-22_13-52](https://user-images.githubusercontent.com/67378322/134331038-802fbccd-bec7-4b6c-b33b-42f410535a49.png)


# "Link Hive account" modal window 
|||
|---|---|
|`TITLE`|Link Hive account|
|`CLOSE`|button to close modal window|
|`DESCRIPTION`|Guests are only allowed to make transfers to their own Hive accounts. This account should be first linked to the guest account. Once you have linked your Hive account, that account will be also registered as the beneficiary of all author and other rewards for guest account @{accountName}|
|`FIELD`|search by user. Placeholder "Find your account". After selecting a user, a card is displayed with a username and a button to delete a user to search for a new one. When the cursor is in a field, it is highlighted in orange|
|`CHECKBOX`|checkbox "Legal notice", way to confirm that you agree with `LEGAL_NOTE`|
|`LEGAL_NOTE`|I hereby confirm that this Hive account belongs to me and that I have full control of this account, including all the private keys associated with it.|
|`OK`|button to confirm action. By default - blocked, when you choose a user and confirm checkbox -> button active |
|`CANCEL`|button to cancel action and close modal window|


![2021-09-22_14-03](https://user-images.githubusercontent.com/67378322/134332526-aeb7890c-1477-4155-a67b-9bdafb5e6b82.png)![2021-09-22_14-05](https://user-images.githubusercontent.com/67378322/134332768-888b408b-20b5-46e2-9565-e0e115117783.png)

# "Blocktrades.us exchange request" modal window 
|||
|---|----|
|`TITLE`|Blocktrades.us exchange request|
|`NAME_FIELD`|This transaction must be confirmed by email:|
|`FIELD`|field to enter email. Placeholder "Enter your email"|
|`CHECKBOX`|checkbox "Legal notice", way to confirm that you agree with `LEGAL_NOTE`|
|`LEGAL_NOTE`|I agree to Blocktrades.us Terms and Conditions of Use. I am at least 18 years of age and do not reside in Prohibited Jurisdictions (New York and Belarus, Burma, Cote D’Ivoire (Ivory Coast), Cuba, Democratic Republic of Congo, Iran, Iraq, Lebanon, Liberia, Libya, North Korea, Sudan, Syria, Somalia, and Zimbabwe).<br>________<br> Where "Blocktrades.us Terms and Conditions of Use" link to https://blocktrades.us/en/terms-and-conditions-of-use|


![2021-09-22_14-11](https://user-images.githubusercontent.com/67378322/134333567-796868da-73ae-4cfd-9792-d06c0c2d91df.png)


### Additional information
- Hide Withdrawal confirmations section in Guests settings [#6416](https://github.com/Waiviogit/waivio/issues/6416)


