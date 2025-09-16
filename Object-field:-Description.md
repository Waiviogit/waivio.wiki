Main modal windows details [Add update object modal window. Main template](https://github.com/Waiviogit/waivio/wiki/Add-update-object-modal-window.-Main-template)

**Description** - field to add description for object.

|||
|--|--|
|`DESC`|textarea to enter description. <br> Placeholder: Full description. <br>Require field. <br> Maximum number of characters - 512.|

![image](https://user-images.githubusercontent.com/67378322/197532584-1d3eee4a-c6c8-41e3-a369-ea9ad8621b58.png)



### View mode
- link "Show more" displays;
- position after block buttons;


(edit mode)

![image](https://user-images.githubusercontent.com/67378322/197532804-8b020c7b-ea8d-4e1f-9e4f-30c2200dca73.png)

(view mode)

![image](https://user-images.githubusercontent.com/67378322/197533090-4be8a256-dcd5-44cc-8908-2d2b5aa4d3ab.png)


### Page displays (example):


![image](https://user-images.githubusercontent.com/67378322/197533482-0ed7030d-14b3-4677-8fa9-363ec832e376.png)

### Additional information
- [object / description] stop removing line breaks from Descriptions. Also increase the max field size to 1,000 characters [#4737](https://github.com/Waiviogit/waivio/issues/4737)
- [object / description] 1. show descriptions above departments 2. if description is up to 200 characters - show it in its entirety at once. If more, then show up to about 150 characters, so that it ends with the end of the phrase (if possible), and then make the Description button, which will open something similar to page in the middle column, where all the description text goes at the beginning, and then pictures from Photos galleries (up to 15) in column width. [#4798](https://github.com/Waiviogit/waivio/issues/4798)
- Open picture in view mode by clicking from Description page [#5264](https://github.com/Waiviogit/waivio/issues/5264)
- [products / Description] now we do not show the description button if the text of this description is short. It is necessary to expand the conditions that even if the description is short, but there is more than one photo in the gallery, then the button must be shown anyway. [#5046](https://github.com/Waiviogit/waivio/issues/5046)
- the description preview (left sidebar) will look for a period in the sentence, so as not to display an incomplete sentence or a broken word.
- Mix paragraphs with pictures from gallery on description page [#5485](https://github.com/Waiviogit/waivio/issues/5485)
- [social.gifts / description] on product, business, link, when displaying description, photos from the gallery are selected. The weight of the collected votes must be taken into account there. There should also be order with tags. [#6863](https://github.com/Waiviogit/waivio/issues/6863)
- [social.gifts / gallery] when inserting images into the description on products, it is important that the sequence matches the votes on updates [#7599](https://github.com/Waiviogit/waivio/issues/7599)
