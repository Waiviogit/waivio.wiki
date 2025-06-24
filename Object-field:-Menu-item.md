Main modal windows details [Add update object modal window. Main template](https://github.com/Waiviogit/waivio/wiki/Add-update-object-modal-window.-Main-template)

**Menu item** - field to add button. Page, list, widget, newsfeed, in general any object that user can find though search, or external link can be added via Menu item.
Style and pictures can be chosen.

|||
|--|--|
|`TITLE`|field to enter button name. <br> Placeholder: Title|
|`Style`|dropdown to choose button style. <br> Label: Style of the button. <br> Dropdown options: <ul><li>Standard - white button with black text, by default;</li><li>Highlight - orange button with white text;</li><li>Icon - picture + title; </li><li>Image - only image.</li></ul>|
|`IMAGE_BLOCK`|block to add image will appear, if user chooses "Icon" or "Image" options in Style dropdown.|
|`TYPE`|dropdown to choose button link type. <br> Label: Link type. <br> Dropdown options: <ul><li>Link - object search, by default;</li><li>Website - to add external link in field.</li></ul>|
|`LINK`|field to search object or add external link. <ul><li>If user chooses "Link" in type dropdown, he sees: Label - Link to an object, Placeholder - Find objects </li> <li>If "Website": Label - Link to a website, Placeholder - Link to a website </li></ul>|


![image](https://user-images.githubusercontent.com/67378322/235447819-4b84585d-8b16-4168-b792-1d0fc9ca0120.png)


### View mode
- position: after options

![image](https://user-images.githubusercontent.com/67378322/235447972-3585661a-06f6-46b3-abac-2752c576e9da.png)



### Page displays (example):

![image](https://user-images.githubusercontent.com/67378322/235448021-41c51271-b30c-4057-b274-d5cb9f43998d.png)

### Types of objects in which there will be a new field
* restaurant
* book
* product
* business
* person
* company
* organization
* service
* app
* crypto
* indices
* commodity
* currency
* stocks
* currecies
* place
* hotel
* motel
* resort
* b&b
* car
* test


## Additional information
* Title for menu item isn't a required field if our object was chosen [#5448](https://github.com/Waiviogit/waivio/issues/5448)
* [object / menu] if the object has a menu, then it should open on the first item, and not in Reviews [#5432](https://github.com/Waiviogit/waivio/issues/5432)
* [menu items / language] there are 4 buttons on the object, but when you select Spanish, only one remains (there are two entries for this button). The rest should be shown, and their names should be taken from the objects (there are Spanish options there). [#6596](https://github.com/Waiviogit/waivio/issues/6596)
* [business / menu] the order of the buttons (menu items) should not change when switching to edit mode
[#7031](https://github.com/Waiviogit/waivio/issues/7031)
* [business / menu items] when a new object is created in the process of adding a Menu Item, there is no need to write the name (Title) in update. It already matches the name of the object. And if the name of the object changes later, the menu item will immediately change. [#6619](https://github.com/Waiviogit/waivio/issues/6619)
* [sites / menu items] Improve the view of menu items on sites using both the business and products templates. [#7491](https://github.com/Waiviogit/waivio/issues/7491)
* [site / menu] If the first menu item on the website is "Website" menu item type, then the main site of the this external link should open. The social site will serve as a redirect to this external site. [#7568](https://github.com/Waiviogit/waivio/issues/7568)