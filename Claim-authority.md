**Claim authority** - automation tool simplifies the process of claiming administrative ownership over all products, their variations mentioned in the specified list, and all embedded lists.
Location: Tools -> Data management -> Claim authority.

## Element description:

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

**`UPLOAD_BTN`**: "Claim authority" button, which opens a `UPLOAD_MODAL_WINDOW` to select the list.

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

## Upload new file modal window
The modal window to download a file to import.

**`TITLE`**: `Upload new file`.

**`TYPE_LABEL`**: `Select object type:`.

**`TYPE_DROPDOWN`**: The dropdown to select the type of objects to be imported. Placeholder - Select. 

Currently, there are 3 types available:
* book;
* product;
* restaurant.

**`LOCAL_LABEL`**: `Select locale:`

**`LOCAL_DROPDOWN`**: The language dropdown. By default, the user language is set.

**`TAGS_CHECKBOX`**: Checkbox for enabling translating tags for the selected locale. Works only for restaurant type. Text: `Translate tags to the selected locale`

**`DESCRIPTION_CHECKBOX`**: Checkbox for enabling description optimization with ChatGPT. The result will be text in 3 paragraphs. Text: `Optimize description with ChatGPT`

**`FILE_LABEL`**: `Upload JSON file:`

**`FILE`**: "Upload file" button to download the import file from user's device.

**`FILE_PREVIEW`**: After the file was loaded, "Upload file" button is changed to the file name with the cross button. 

**`FILE_NOTE`**: `The JSON file must be created according to the Datafiniti.io data schema.`

**`AUTHORITY_NOTE`**: `Claim authority:`

**`AUTHORITY_DROPDOWN`**: The dropdown to choose the authority type for the imported objects from the user.

2 types:
* administrative - by default;
* ownership.

**`AUTHORITY_NOTE`**: `Administrative authority indicates that other non-competing object updates posted by other users are allowed. Ownership authority indicates that all updates by other users must be ignored.`

**`CANCEL`**: "Cancel" button to cancel action and close the modal window.

**`SUBMIT`**: "Submit" button to confirm the action and start import.

![image](https://user-images.githubusercontent.com/67378322/235421268-91158783-e210-44f4-aca1-7db0cd516463.png)

![image](https://user-images.githubusercontent.com/67378322/235421310-e94dc69b-754a-415f-8e0e-646a8ab4d768.png)

## Object list modal window
The modal window with an object list that was imported.

**`CROSS`**: The button to close the modal window.

**`LIST`**: Consist of the name of the permlink, this is a link to the page of the object.

![image](https://github.com/Waiviogit/waivio/assets/67378322/06cf9caf-3ff7-44ed-b7c4-a5408ce6407f)

## Stop modal window
The modal window with to stop the import.

**`TITLE`**: `Stop JSON data file import`

**`TEXT`**: `Once stopped, the import cannot be resumed. To temporarily suspend/resume the data import, please consider using the Active checkbox.`

**`SUBMIT`**: "Stop import" button to submit the stop action.

**`CANCEL`**: "Cancel" button to cancel action and close the window.

![image](https://user-images.githubusercontent.com/67378322/229457685-46ce4951-f530-4b38-8c52-d03ea7c8067d.png)

## Additional information
- Tasks list [link](https://github.com/Waiviogit/waivio/wiki/Object-import)
- When analyzing an uploaded file, regional types (amazon.ca, amazon.pl etc.) are equated with asins. That is, if an object was created with a product ID - type: amazon.ca, id: {number}, then during import, if the asins of the import matches the id of this object, then updates will be added to this object, a new object will not be created.[#5154](https://github.com/Waiviogit/waivio/issues/5154#issuecomment-1506486947)
- Add skip/limit for history table for data import and claim authority table [#5696](https://github.com/Waiviogit/waivio/issues/5696)
- Add waiv upvoting mana and resource credit to data import page [#5531](https://github.com/Waiviogit/waivio/issues/5531)
