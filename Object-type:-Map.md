**Map** object type is designed to display a map as a separate object, with its own page for sites.

## Update-fields:
```
Parent

MAP
Map list
Map areas
Desktop view
Mobile view
Object types
Map tags

ABOUT
Name
Description
Tag category
Tag
Gallery item
Website

REVIEWS
Pin
Remove

SETTINGS
Avatar
Title
Background
Status
Authority

```

## View mode
There is a "Map" tab that displays the map in the center column.
![image](https://github.com/Waiviogit/waivio/assets/67378322/e2fd6cf5-b184-470c-bd77-7f5f172c204d)


## Map fields:
- **Map list**: (mapList)  Selecting the main list, all objects, including embedded ones, will be displayed on the map.
- **Map areas**: (mapRectangles) Specifies the areas on the map where objects will appear on the website.
- **Desktop view**: (mapDesktopView) Choose the default map view for desktop.
- **Mobile view**: (mapMobileView) Choose the default map view for mobile.
- **Object types**: (mapObjectTypes) Choose the object types to be displayed on the map.
- **Map tags**: (mapTags) Choose the tags to filter objects on the site.

![image](https://github.com/Waiviogit/waivio/assets/67378322/47a44af0-0903-4aa2-96bc-62bb32d4a075)

 

## Map areas
Map as seen on the Areas page in the dining.gifts site template

Text:
Areas
Press + to add a new area. Click X to remove the area. Zoom in for controls.
All objects within the specified areas on the map will be displayed.
![image](https://github.com/Waiviogit/waivio/assets/67378322/686e8f5d-46ee-477f-86a5-373ccf03317e)

## Desktop view
Map as seen on the Configuration page in the dining.gifts site template.
Select area button opens a full-screen map, where the user can click OK, to submit the map.

Text:
Desktop view
Select the initial map focus for the desktop site.

![image](https://github.com/Waiviogit/waivio/assets/67378322/c050d05f-0792-4a2e-a847-99a949259ee7)
![image](https://github.com/Waiviogit/waivio/assets/67378322/d25afebd-c4d4-4855-804d-ca44a925b5f2)

## Mobile view
Map as seen on the Configuration page in the dining.gifts site template.
Select area button opens a mobile version of the map, where the user can click OK, to submit the map.

Text:
Mobile view
Select the initial map focus for the mobile site.

![image](https://github.com/Waiviogit/waivio/assets/67378322/da0bce82-efce-493f-8a72-14c21ed33634)
![image](https://github.com/Waiviogit/waivio/assets/67378322/e89faf0b-ddbf-4fad-9444-f50dd8f787c6)

## Object types
(Similar to the newsfeed filter list types)
A search-dropdown menu containing all object types is available. 
Users have the option to select more than one object type ("and" word in interface). 
Only one update will be selected as the winner and displayed in the end.

Text:
Object types
Select a type
Filter objects by type to display only selected ones on the map.

![image](https://github.com/Waiviogit/waivio/assets/67378322/e41818a3-55e9-4ed5-b11f-892cdea85c96)

## Map tags
(Similar to the newsfeed filter rules)
A search menu by hashtag. 
Users have the option to select more than one tag ("and" word in interface). 
Only one update will be selected as the winner and displayed in the end.

Text:
Map tags
Find a tag
Narrow down map content by selecting tags.
![image](https://github.com/Waiviogit/waivio/assets/67378322/7a6c3a12-c22a-4012-974b-b273be638c99)


## Map list
A search menu by list. 

Text:
Map list
Find a list
By selecting the main list, all objects, including embedded ones, will be displayed on the map.

![image](https://github.com/Waiviogit/waivio/assets/67378322/47370e96-1eaa-4aa5-9d2b-c7c46e90fbe9)

## Map on social sites
The map is displayed in full-screen format. In the left sidebar, there are Object Cards, similar to the dining gifts feature.
![image](https://github.com/user-attachments/assets/8b9dc10d-5952-4403-b3d8-d2af475f719e)

## Info-block
On social site maps, an information block will display if the map has a description. An info icon-button on the right side of the search panel will open a modal with a title, description, and avatar, similar to the list view layout.
The modal opens automatically on a user’s first visit to the map page and won’t reappear on future visits, as recorded in cookies.
![image](https://github.com/user-attachments/assets/92b020c0-c395-4fe0-9e16-0f1f2f7c4908)
![image](https://github.com/user-attachments/assets/09bb2f64-25e0-4004-97fd-8bee0ffb9623)

### Additional information
* [social sites / map] See the display of items on the map. Divide the coordinates into 4 parts from the center, and send this in 4 requests. [#6660](https://github.com/Waiviogit/waivio/issues/6660)
* [map / hashtags] filter by hashtags shows only one winning tag when it should show all tags (Ethereum, HBD, etc.) [#6625](https://github.com/Waiviogit/waivio/issues/6625)
* [map / menu item] The map should open within an object like a nested one when selected from the menu items. [#6627](https://github.com/Waiviogit/waivio/issues/6627)
* [map / desktop] after selecting desktop view, in update the map is shown strangely, also incorrectly on Waivio in Map View, but on Social.Gifts the map is shown as specified. [#6610](https://github.com/Waiviogit/waivio/issues/6610)
* [object / map] Add map implementation for object map on Waivio [#6504](https://github.com/Waiviogit/waivio/issues/6504)
* [social sites / map] Add map object implementation for social sites (1 version, without search and filters) [6552](https://github.com/Waiviogit/waivio/issues/6552)
* [map / about map] Add information block for map on sites [#7019](https://github.com/Waiviogit/waivio/issues/7019)
* [map / list] in the left column the priority should be for promoted and rewards campaigns [#7149](https://github.com/Waiviogit/waivio/issues/7149)
