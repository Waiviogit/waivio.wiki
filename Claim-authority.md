**Claim authority** - automation tool simplifies the process of claiming administrative ownership over all products, their variations mentioned in the specified list, and all embedded lists.
Location: Tools -> Data management -> Claim authority.

## Element description

**`TITLE`**: `Claim authority bot`

**`SWITCH`**: The switch that shows authorization status, red - user is not authorized for import, green - authorized. After clicking, the HiveSigner page is opened, in order to give authorization or revoke it. 

**`TEXT`**: 
```
The search functionality on custom websites is restricted to objects that are claimed by the website owner and trusted authorities (objected added to their profile shops). This tool simplifies the process of claiming administrative ownership over all products, their variations mentioned in the specified list, and all embedded lists.

Each claim must be approved by the user with an upvote equivalent to $0.001 in WAIV power.

If the account's WAIV power drops below $0.001 USD, or if the WAIV power reaches the predetermined threshold, the authority claiming process will proceed at a slower speed.
```

**`AUTH`**: text with the link "Authorize now / Remove authorization", which leads to HiveSigner page in order to give authorization (Authorize now) or revoke it (Remove authorization). 
```
The Claim authority bot requires authorization to upvote data updates on your behalf: Authorize now
The authorization is completed via HiveSigner and can be revoked at any time.
```
**`THRESHOLD_NOTE`**: `WAIV voting power threshold: {amount}% (change)`

**`VOTE_SLIDER`**: "change" - the link, which opens a `VOTE_MODAL_WINDOW` to choose the vote power.

**`NOTE`**: `The claim authority bot will pause if WAIV voting power on the account drops below the set threshold.`

**`STATUS`**: Block that displays the amount of user resources. <br> Text:
```
Status of the user account:
WAIV upvoting mana: {amount}%
Resource credits: {amount}%
```

**`DISCLAIMER`**: `The Claim authority bot service is provided on as-is / as-available basis.`

**`UPLOAD_BTN`**: "Claim authority" button, which opens a `MODAL_WINDOW` to select the list.

![image](https://github.com/Waiviogit/waivio/assets/67378322/021bca13-4d5f-46d6-9846-a2509a08072b)

![image](https://github.com/Waiviogit/waivio/assets/67378322/f4ae43dc-ead7-4479-b247-792e55d3bbd5)


## Active table
The table with active claim. 

**`ACTIVE`**: Column - "Active". Activation checkbox. If active - claim is active, if not - not active.

**`DATE`**: Column - "Start date". Claim start date.

**`OBJECTS_NUMBER`**: Column - "Number of objects". Displays the number of objects found during the initial list scan.

**`CLAIMED_OBJECTS`**: Column - "Claimed objects". Displays the number of objects that have already been claimed. The number is clickable, it is a link to open a `OBJECT_LIST_MODAL_WINDOW` with object links that were claimed.

**`ACTIONS`**: Column - "Actions". Having actions to completely stop the claim. After clicking on "stop" link, `STOP_MODAL_WINDOW` is opened. After the claim is stopped, the claim record will be displayed in the "History" table.

**`SHOW_MORE`**: A "Show More" button will appear if there are more than 30 records.

![image](https://github.com/Waiviogit/waivio/assets/67378322/28eb8514-9942-4d2d-a4c7-7cd4ee37d481)
![image](https://github.com/Waiviogit/waivio/assets/67378322/cbfe296a-3015-4df8-b463-97e4932c7e42)



## History table
The table with completed or stopped claims. 

**`TITLE`**: `History`

**`DATE`**: Column - "Start date". Claim start date.

**`END_DATE`**: Column - "Finish date". Claim end date.

**`BASE_LIST`**: Column - "Base list". Displays the list that have been claimed. The number is clickable, it is a link to open a `OBJECT_LIST_MODAL_WINDOW`.

**`NUMBER_OF_OBJECTS`**: Column - "Number of objects". Displays the number of objects found during the initial parsing of the import file.

**`CLAIMED_OBJECTS`**: Column - "Claimed objects". Displays the number of objects that have been posted.

**`SHOW_MORE`**: A "Show More" button will appear if there are more than 30 records.


![image](https://github.com/Waiviogit/waivio/assets/67378322/f4d68f51-7125-48f8-a2ec-ca59b9e5d9ba)


## Vote modal window
The modal window with a slider to select the minimum threshold for the WAIV vote power, up to which the import will work.

**`CROSS`**: The button to close the modal window.

**`SLIDER`**: The slider to choose. By default - 70%.

**`SUBMIT`**: "OK" button to submit/save the selection.

**`CANCEL`**: "Cancel" button to cancel the selection and close the window.

![image](https://user-images.githubusercontent.com/67378322/229374454-5707210e-0ce3-4545-b39b-f085d9eb2c41.png)

## Claim authority modal window
The modal window to choose a list to claim.

**`TITLE`**: `Claim administrative authority`.

**`FIELD_LABEL`**: `Select list or map:`.

**`SEARCH`**: The search to find the list or map with objects to be claimed. Placeholder - Find object. 

**`EMBEDDED_LISTS`**: Checkbox `Include objects from embedded lists` that signal the bot to include objects from embedded lists as well. Active by default.

**`CANCEL`**: "Cancel" button to cancel action and close the modal window.

**`SUBMIT`**: "Submit" button to confirm the action and start claim.

![image](https://github.com/user-attachments/assets/69ec4fd0-1141-4dfc-87bf-dfc36c4e0b6e)
![image](https://github.com/user-attachments/assets/7211b3c8-590f-48f4-9e2f-ebc925d2a9aa)


## Link modal window
The modal window with a base list or map that was claimed.

**`CROSS`**: The button to close the modal window.

**`LINK`**: Consist of the name of the permlink, this is a link to the page of the object.

![image](https://github.com/Waiviogit/waivio/assets/67378322/be666581-6b98-4d76-8f20-ee336e77a8cd)

## Stop modal window
The modal window with to stop the import.

**`TITLE`**: `Stop claim authority`

**`TEXT`**: `Once stopped, the claim authority cannot be resumed. To temporarily suspend/resume the claim authority, please consider using the Active checkbox.`

**`SUBMIT`**: "Stop claim" button to submit the stop action.

**`CANCEL`**: "Cancel" button to cancel action and close the window.

![image](https://github.com/Waiviogit/waivio/assets/67378322/ab65a55e-4995-4d58-bef3-079336593f18)

## Additional information
- [tools / claim bot] assisting users in claiming admin ownership for objects referenced from a list [#5526](https://github.com/Waiviogit/waivio/issues/5526)
- [data import / claim auth] in the Claim Authority bot history you should show statistics on new claims, not the total number. In this case, the last three claims are for the same list. [#6668](https://github.com/Waiviogit/waivio/issues/6668)
- [data import / claim bot] you need to claim not only the objects listed in the lists, but also the lists themselves (we have allowed searching for them on websites and this is now in demand) [#6669](https://github.com/Waiviogit/waivio/issues/6669)
- [bots / claim auth] allow the use of map types to select a subset of objects for the Claim Authority bot [#6689](https://github.com/Waiviogit/waivio/issues/6689)

