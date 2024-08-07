**Primary card** - This card represents an object that serves as the main focus of a campaign. Examples of primary objects include a restaurant, brand, or business. The primary card has a broader and more comprehensive scope.
|Element|Description|
|-------|----------|
|`AVATAR`| object avatar, after clicking - the object page is opened. |
|`NAME`| object name, after clicking - the object page is opened. |
|`PARENT`| parent of the object. If the object has no parent, then nothing is displayed. if present, it displays above the object name, in gray letters, after clicking - the primary object page is opened. |
|`RATING`| object rating. There is an opportunity to vote on stars. |
|`OBJECT_TYPE`| object type. Not clickable. |
|`TAGS`| object tags. Display the 2 with the highest weight. Not clickable.
|`ADDRESS`| object address without postcode and country. Not clickable.
|`INFO`| if the object has a title, then it is displayed, if there is no title, but there is a description, the description is displayed. If there is no title and description, nothing is displayed. Not clickable.
|`PRICE`| object price. Not clickable.
|`YOU_EARN`| YOU EARN: {currencyIcon} {price} - the largest review reward is displayed. |
|`EARN`| button "Earn {price} {currency}" to go to the list of secondaries of objects. On the same page, the content of the central feed changes to a list of secondaries by cards. If the primary object contains several secondary objects and there is a range of prices, then only the maximum value is indicated with the prefix "Earn up to {price}". {price} - on the card, the amount must be shown with two decimal places
|`HEART`| button to add to shop. If primary object is book or product type.|


> Everything that is displayed on the card, regulated, edited, added to the object page.


![image](https://user-images.githubusercontent.com/67378322/222456786-75ce152a-3c54-4499-bb0c-326392325681.png)

![image](https://user-images.githubusercontent.com/67378322/222456881-7f7078f0-9886-43d8-8174-44513af0b967.png)

## Primary Reward Card on Social Sites
|Element|Description|
|-------|----------|
|`TITLE`|Share photos & earn $ {amount}|
|`SPONSOR`|sponsor's avatar and name, that link to the user profile, and "(sponsor)" mark.|
|`EARN`|button "Earn {price} {currency}" to go to the list of secondaries of objects.|

![image](https://github.com/user-attachments/assets/cad39d4a-61d0-4326-a5f0-16bd338bb0f0)

## Additional information
- [social.gifts / rewards] There are rewards on the object, but they are not on the object page. [#6684](https://github.com/Waiviogit/waivio/issues/6684)

