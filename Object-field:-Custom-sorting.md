Main modal windows details [Add update object modal window. Main template](https://github.com/Waiviogit/waivio/wiki/Add-update-object-modal-window.-Main-template)

**Custom sorting** - field to sort other buttons (List, Page, Button, News filter, Blog, Form), purpose to show buttons in a certain way.

|||
|--|--|
|`ITEM`|all active updates (List, Page, Button, News filter, Blog, Form) will display. User can drag it. Item has: <ul><li>button name</li><li>button type</li></ul>|

![image](https://user-images.githubusercontent.com/67378322/197506952-c1777a9b-a4af-4486-86dd-b6514f50cc80.png)




### View mode in left sidebar:
- after application, the buttons are arranged in the specified order
- if the object has added a custom sorting, we will open the {first button}, if it list or page or blog or newFilter, when user opens the object.


### Page displays (example):


![image](https://user-images.githubusercontent.com/67378322/197507791-56788062-b8e1-41cb-8eab-37ba95158ed0.png)


# Custom sorting for List object type

Custom sorting for a list has a different purpose - to order objects placed in the list.
Items - all object placed in the list.
Custom sorting here has checkbox: 
- active - display object;
- inactive - hide object.
By default, all active.

After adding this sorting, the list will have one additional sorting "Custom".
If the object has this sorting, then this sorting will be selected when the page is opened.
If user has one custom sorting, and he wants to add one more, in modal window update he will see last active custom sorting

(before)

![image](https://user-images.githubusercontent.com/67378322/197509180-d21694c8-12d3-4271-bd18-9852a7ab4540.png)

(open modal)

![image](https://user-images.githubusercontent.com/67378322/197509273-eb6a0dae-79cf-4295-a550-dcc923e9690a.png)

(after adding)

![image](https://user-images.githubusercontent.com/67378322/197509691-d544193e-a4c0-45dd-9f0f-61b07ddbb6b7.png)

(open modal one more time)

![image](https://user-images.githubusercontent.com/67378322/197510639-8acc0bc3-214c-4c21-b695-785a9a2a6847.png)

## Additional information
- [list / items] there is a custom sorting in the list and it looks like new items are not shown after that. If new items appear in addition to the items included in custom sorting, they should be shown at the end of the list. [#4883](https://github.com/Waiviogit/waivio/issues/4883)
- [list / sorting] Large lists are difficult to sort manually. To begin with, it is suggested to add sorting options to the Custom sorting dialog to simplify manual sorting. [#7850](https://github.com/Waiviogit/waivio/issues/7850)
- [list / sorting] Add sorting mode and sort by functionality. [#7862](https://github.com/Waiviogit/waivio/issues/7862) [#7860](https://github.com/Waiviogit/waivio/issues/7860) [#7861](https://github.com/Waiviogit/waivio/issues/7861)

