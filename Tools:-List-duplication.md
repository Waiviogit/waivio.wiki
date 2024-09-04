## List Duplication
Creates copies of lists, including all embedded lists and links to products or other objects. It uses ChatGPT to rewrite titles and descriptions for all lists.
Location: Tools -> Data management -> List duplication.

## List Duplication Elements Description

**Title**: List Duplication Bot

**Switch**: The switch that shows authorization status. Red indicates the user is not authorized for import, and green indicates authorized. Clicking the switch opens the HiveSigner page to grant or revoke authorization.

**Text**:
```
This bot creates copies of lists, including all embedded lists and links to products or other objects. It uses ChatGPT to rewrite titles and descriptions for all lists.

Each update must be approved on behalf of the user with an upvote equivalent to $0.001 in WAIV power.

If the WAIV power on the account is insufficient to cast a $0.001 USD vote, or if the WAIV power reaches the specified threshold, the list duplication process will continue at a slower pace.
```

**Auth**: Text with the link "Authorize now / Remove authorization," which leads to the HiveSigner page to grant authorization (Authorize now) or revoke it (Remove authorization).
```
The List Duplication Bot requires authorization to upvote data updates on your behalf: Authorize now
The authorization is completed via HiveSigner and can be revoked at any time.
```

**Threshold Note**: WAIV voting power threshold: {amount}% (change)

**Vote Slider**: "Change" - the link opens a Vote modal window to select the voting power.

**Note**: The list duplication bot will pause if WAIV voting power on the account drops below the set threshold.

**Status**: Block that displays the amount of user resources. <br> Text:
```
Status of the user account:
WAIV upvoting mana: {amount}%
Resource credits: {amount}%
```

**Disclaimer**: The List Duplication Bot service is provided on an as-is / as-available basis.

**Upload Button**: "Add List" button, which opens a modal window to select the list.

![image](https://github.com/Waiviogit/waivio/assets/67378322/442256c7-92db-4e6e-8230-24f8e1c2259b)



## List Duplication Active Table
The table with active duplications.

**Active**: Column - "Active". Activation checkbox. If checked, the duplication is active; if unchecked, the duplication is not active.

**Date**: Column - "Start date". The date when the duplication started.

**Number of Objects**: Column - "Number of objects". Displays the number of objects found during the initial list scan.

**Number of Lists**: Column - "Number of lists". Displays the number of lists found during the initial list scan.

**Posted Lists**: Column - "Posted lists". Displays the number of lists that have already been duplicated. The number is clickable and links to an OBJECT_LIST_MODAL_WINDOW showing the main list that was created and duplicated.

**Voted Updates**: Column - "Voted updates". Displays the number of updates that have already been created and voted on.

**Actions**: Column - "Actions". Provides options to completely stop the duplication. Clicking the "stop" link opens a STOP_MODAL_WINDOW. Once the duplication is stopped, the record will be displayed in the "History" table.

**Show More**: A "Show More" button will appear if there are more than 30 records.

![image](https://github.com/Waiviogit/waivio/assets/67378322/ffcd2612-39e2-4f70-a9c0-37d6992a49c0)



## List Duplication History Table
The table with completed or stopped duplications.

**Title**: `History`

**Date**: Column - "Start date". The date when the duplication started.

**End Date**: Column - "Finish date". The date when the duplication ended.

**Base Object**: Column - "Base object". Displays the main list that was created. The number is clickable and links to an OBJECT_LIST_MODAL_WINDOW showing the main list that was duplicated.

**Number of Objects**: Column - "Number of objects". Displays the number of objects found during the initial parsing of the import file.

**Number of Lists**: Column - "Number of lists". Displays the number of lists found during the initial parsing of the import file.

**Voted Updates**: Column - "Voted updates". Displays the number of updates that have been voted on.

**Show More**: A "Show More" button will appear if there are more than 30 records.
![image](https://github.com/Waiviogit/waivio/assets/67378322/dcb28c4f-ef53-4ceb-992d-9fca1a6ba031)


## List Duplication Vote Modal Window
The modal window for selecting the minimum threshold for WAIV vote power, which determines how long the import process will continue.

**Cross**: The button to close the modal window.

**Slider**: The slider to adjust the threshold. By default, it is set to 70%.

**Submit**: The "OK" button to save and apply the selected threshold.

**Cancel**: The "Cancel" button to discard changes and close the window.

![image](https://user-images.githubusercontent.com/67378322/229374454-5707210e-0ce3-4545-b39b-f085d9eb2c41.png)

## List Duplication Modal Window
The modal window for selecting a list to duplicate.

**Title**: `List Duplication Bot`

**Field Label**: `Select List:`

**Search**: A search field to locate the list with objects to be duplicated. Placeholder text: "Find object."

**Embedded Lists**: Checkbox labeled `Process Embedded Lists` to include objects from embedded lists as well. This option is enabled by default.

**Cancel**: "Cancel" button to abort the action and close the modal window.

**Submit**: "Submit" button to confirm the selection and initiate the duplication process.

![image](https://github.com/Waiviogit/waivio/assets/67378322/b64a9c22-3e84-4cbb-b1e4-ccb067f4d4d2)
![image](https://github.com/Waiviogit/waivio/assets/67378322/ca473eb0-2e16-4cf0-93e9-60dd4f79330b)


## List Duplication Object List Modal Window
The modal window displaying the base list that was claimed.

**Cross**: The button to close the modal window.

**List**: Displays the name of the permlink, which is a link to the page of the object.

![image](https://github.com/Waiviogit/waivio/assets/67378322/be666581-6b98-4d76-8f20-ee336e77a8cd)

## List Duplication Stop Modal Window
The modal window to stop the list duplication process.

**Title**: `Stop List Duplication`

**Text**: `Once stopped, the list duplication cannot be resumed. To temporarily suspend or resume the list duplication, please consider using the Active checkbox.`

**Submit**: "Stop" button to confirm and execute the stop action.

**Cancel**: "Cancel" button to abort the action and close the window.

![image](https://github.com/Waiviogit/waivio/assets/67378322/bb8dac5d-267f-4d51-93af-f5fe1d63e156)

## Additional information
- List duplicator bot [#5913](https://github.com/Waiviogit/waivio/issues/5913)
- [list duplication / chatGPT] when duplicating lists, you need to rewrite their titles and descriptions using ChatGPT [#6065](https://github.com/Waiviogit/waivio/issues/6065)
- [list duplication / text] change text: 1. List duplication; 2. List duplication bot; 3. This bot creates copies of lists, including all embedded lists, and links to products or other objects. It uses ChatGPT to rewrite titles and descriptions for all lists. [#6064](https://github.com/Waiviogit/waivio/issues/6064)


