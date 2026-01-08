* [Insert menu](https://github.com/Waiviogit/waivio/wiki/Editor.-Insert-menu)
* [Toolbar](https://github.com/Waiviogit/waivio/wiki/Editor.-Toolbar)
* [Editor. Feature list](https://github.com/Waiviogit/waivio/wiki/Editor.-Feature-list)

Only an authorized user can create posts, no difference is the hive user or the guest.

To open the editor, you can click on the pencil picture in the header or on the "Write quick post" block in feeds (Trending, Hot, New, My feed, and other feeds).

![2021-04-14_11-00](https://user-images.githubusercontent.com/67378322/114675221-ae0c2080-9d10-11eb-8ed3-355563f8cece.png)


- when open the editor, the cursor is in the field for writing text
- if the cursor is in the title field, the field is highlighted
- the maximum number of characters in the title field is - 255, when entering 256 - a character cannot be entered, a notification is displayed "Title can't be longer than 255 characters."
- Placeholders: <ul><li>title - Title</li><li>field for text - Write your story...</li><li>field for search - Search by name</li></ul>




### Draft status
A status that displays the status of changes. If nothing is entered in the editor, only open, there is no status. If something was entered, added, then it will be displayed.
<br>During saving - "Saving..." with a red dot at the beginning.
<br>With a successful save - "Saved" with a green dot at the beginning.
<br>After 1.5 seconds of inactivity, the draft is saved

### Ready to publish button
Button "Ready to publish" blocked if one of the fields is empty (title, context).

### Attach
A field for inserting an object link opens. This is the object search field. After searching for an object and clicking on it, the field will collapse the object will be added - a link in the text and a card under the field

***

## Fix:
- if the cursor is in the field for writing text, then it is highlighted (as in the title)
- so that the cursor does not jump to the end, after adding something
- so that the cursor does not twitch after adding something

https://user-images.githubusercontent.com/67378322/115019327-b9eb1480-9ec1-11eb-9379-20e9f084cff7.mp4


***

## Drafts
Right sidebar showing 4 most recent drafts. The most recent draft is the topmost. After 1.5 seconds of inactivity, the draft is saved

![2021-04-22_13-41](https://user-images.githubusercontent.com/67378322/115701419-70427400-a370-11eb-9776-ea1350f0fb5d.png)

||Right sidebar. Drafts|
|-------|------|
|`SIDEBAR TITLE`| "Last drafts"|
|`DRAFT TITLE`|the title of the title is pulled up from the title of the post. If no title has been entered, it will be saved with the name "Untitled draft".|
|`TIME`|time saving last changes|
|`SHOW MORE`|link to go to the drafts page|

https://user-images.githubusercontent.com/67378322/115702910-29ee1480-a372-11eb-9d38-ebacf5f1c1b0.mp4

***

## Create new object
Right sidebar of the ability to create new objects. After clicking on one of the items, a modal opens to add an object with a locked type of object that you clicked on.

![2021-04-22_13-57](https://user-images.githubusercontent.com/67378322/115703707-1db68700-a373-11eb-920c-b5d30838a6aa.png)

||New object|
|--|---|
|`TITLE`|"Create new object"|
|`INITIAL LIST`|5 types of objects are displayed:<ul><li>hashtag</li><li>restaurant</li><li>dish</li><li>business</li><li>product</li></ul>|
|`SHOW MORE`|link to increase the list by 5 points. When the list is over, the link disappears|


***


# Preview
Modal window to display the post in the final result. The modal window opens after clicking on "Ready to publish" button.

|||
|---|---|
|`MODAL WINDOW TITLE`|"Preview"|
|`CLOSE`|cross button, to close the modal window, return to the post writing mode|
|`POST TITLE`|post title display|
|`POST`|directly the post itself, with the display of all video elements, pictures, etc.|
|`HASHTAGS`|field for adding a hashtag. You need to enter the name of the hashtag and click on the enter - the hashtag will appear. Placeholder - "Add hashtags (without #) here)|
|`LEGAL`|checkbox for confirming a legal agreement to publish a post on the blockchain. <br>Text: "I understand that this post will be published on the Hive social blockchain and that it could be reproduced on many websites around the world. I also acknowledge that the content and images in this post do not infringe the rights of other parties.". <br>After activating the checkbox, you can publish the post, the button "Publish" is activated.|
|ADVANCED SETTINGS|advanced settings are different for the guest-user and for the hive-user|

|Guest| Advanced setting|
|--|---|
|`AREA`|after clicking on the area with the inscription "Advance settings", a block with additional parameters will open|
|`REWARD`|"Reward: 100% Hive Power"|
|`BENEFICIARIES`|Text if guest-user doesn't have a linked hive account "Share 3% of this post rewards with Waivio", and if he has a linked hive account "Share 3% of this post rewards with Waivio and 97% {hiveAccount}".  |
|`NOTE`|"Note: Guest accounts can not change these settings"|
|`OBJECT WEIGHTS`|if there are no attached objects in the post, then nothing is displayed. If there are objects in the post, then the overall progress bar is displayed - 100%, it cannot be changed. And below there is a conditional list with the name of the object and the progress bar, the percentage of the total. By default, percentages are distributed evenly, that is, 1 object - 100%, 2 objects - 50% each, etc. The percentage of objects can be changed. If there is only one object, then one general progress bar is displayed|

|Hive-user| Advanced setting|
|--|---|
|`AREA`|after clicking on the area with the inscription "Advance settings", a block with additional parameters will open|
|`REWARD`|drop-down to select an option to receive a reward.<ul><li>100% Hive Power</li><li>50% HBD and HP</li><li>Declined</li></ul> <br>The default is "50% HBD and HP"|
|`LIKE`|checkbox, after activation, so that after the post is published on the post, the author is immediately liked|
|`BENEFICIARIES`| field for user search. You can add a user who will receive a certain percentage of the post reward. Below is a conditional list of users with a progress bar that receive rewards for the post: <ul><li>the author himself - his progress bar cannot be changed manually, it depends on the percentage of others</li><li>waivio - by default 3%, can be changed</li><li>and other users if they were added</li></ul> |
|`OBJECT WEIGHTS`|if there are no attached objects in the post, then nothing is displayed. If there are objects in the post, then the overall progress bar is displayed - 100%, it cannot be changed. And below there is a conditional list with the name of the object and the progress bar, the percentage of the total. By default, percentages are distributed evenly, that is, 1 object - 100%, 2 objects - 50% each, etc. The percentage of objects can be changed. If there is only one object, then one general progress bar is displayed|
***



***

- if the user typed the # symbol, then a dropdown opens immediately with a search for hashtags & objects (like in Discord); if the user selects an object, then it is inserted in the usual way, if there are no more entries, then we simply highlight the first word (up to the first space) as hashtag and continue typing [#2165](https://github.com/Waiviogit/waivio/issues/2165)
- the list of predictions should not disappear by space, but only if nothing has already been found [#4051](https://github.com/Waiviogit/waivio/issues/4051)

- when Copy / Paste text containing pictures from URLs, the pictures must be transferred to the editor with the same URLs and displayed immediately. This will make it much easier to create Page objects from posts.
https://github.com/Waiviogit/waivio/issues/2635

# Supported video
|Name|Link|
|---|--|
|YouTube|https://www.youtube.com/|
|YouTube Shorts|https://www.youtube.com/shorts/|
|BitChute|https://www.bitchute.com/|
|Rumble|https://rumble.com/|
|Vimeo|https://vimeo.com/|
|DTube|https://d.tube/|
|3Speak|https://3speak.tv/|
|Odysee|https://odysee.com/|
|Twitch|https://www.twitch.tv/|
|PeerTube|https://media.zat.im/videos/local|
|TikTok|https://www.tiktok.com/en/|
|Instagram|https://www.instagram.com/|
|Facebook|https://www.facebook.com/|

A video is highlighted before deletion, similar to how it works for images: on the first Backspace press, the video will be highlighted; on the second press, it will be deleted.

## Images
- If Backspace is pressed near a picture, the picture will first be selected. Pressing Backspace again will delete it.
- Added the ability to attach a link to an image, enabling redirection to the specified URL when the image is clicked. When an image is selected, a new button appears that opens a modal for entering the link. The same functionality has been implemented for images inside tables as well.
- Added the ability to add image text attribution for images.
  - If attribution text is present in the source post, it is now automatically displayed with the image.
  - When a user clicks on an image in the editor, a new button appears allowing them to manually add or remove attribution text.
  - Clicking the button opens an input field.
  - The user can enter the attribution text and press Enter to save it.
  - The saved text is displayed under the image.
  - If attribution text already exists, the same button allows the user to delete it.
  - In the “+” (Add Image) window, an additional field has been added to enter image attribution text after the image is loaded.

## Additional information:
- under the editor, you need to repeat the drafts from the right column, which is on the desktop. Otherwise, you won't be able to reach the draft at all.  [#4218](https://github.com/Waiviogit/waivio/issues/4218)
- [editor / comments] object search with # should work in comments [#4364](https://github.com/Waiviogit/waivio/issues/4364)
- If there are no tags on waivio, and the user wrote them in editor, then it needs to be added to json_metadata in tags [#5431](https://github.com/Waiviogit/waivio/issues/5431)
- Increase image size to 30 MB [#6070](https://github.com/Waiviogit/waivio/issues/6070)
- [comments / links] in the comment there was a link to pacific.dining.gifts, however, when displayed on Waivio, it was replaced by waivio.com. In this case, there should be no substitution for the local host. [#6190](https://github.com/Waiviogit/waivio/issues/6190)
- [social.gifts / default hashtag] the hashtag is added by default, but if the user wants to delete it, he must have this option. [#6155](https://github.com/Waiviogit/waivio/issues/6155)
- Add an empty line and cursor before the links in editor after clicking Write a new review and when writing review [#6249](https://github.com/Waiviogit/waivio/issues/6249)
- [guest / post beneficiaries] Allow guest users to add and change post beneficiaries in the editor [#6422](https://github.com/Waiviogit/waivio/issues/6422)
- [data import / duplicates] during repeated imports, if the pictures are saved locally, they are duplicated each time. Suggestion: form the file name from the checksum of the image to avoid duplicates [#6681](https://github.com/Waiviogit/waivio/issues/6681) - it is for all images. A checksum is always created when we upload an image on Waivio, not only during import.
- The default links we're adding to the editor does not have the original site host on external resources after clicking "Write Review" and publishing a post on sites and Waivio [#7010](https://github.com/Waiviogit/waivio/issues/7010)
- [social.gifts / comments] Links to objects in comments and posts on social.gifts should lead not to Waivio, but to this social.gifts site. Otherwise, owners lose interest in linking posts to objects. [#6945](https://github.com/Waiviogit/waivio/issues/6945)
- [editor / TikTok] in the TikTok video editor itself, it is inserted correctly (both the video URL and the specialized URL), but in the preview, both videos are not shown [#7097](https://github.com/Waiviogit/waivio/issues/7097)
- [editor / image] If Backspace is pressed near a picture, the picture must first be selected. Then, when Backspace is pressed again, it will be deleted. [#7358](https://github.com/Waiviogit/waivio/issues/7358)
- [editor / empty lines] some blank lines are lost in Preview mode. Now they are correctly saved in drafts, but they need to be displayed correctly in the final post. [#4091](https://github.com/Waiviogit/waivio/issues/4091)
- [editor / copy-paste] Enter (add a blank line) is not always pressed when inserting text with images. [#7359](https://github.com/Waiviogit/waivio/issues/7359)
- [editor / cursor] if the text contains #,,, then after this symbol the cursor stops moving up/down and you cannot press Enter (move to a new line). This blocking mode should only work as long as there are search results. This mode does not need to be left on for the entire paragraph. [#5960](https://github.com/Waiviogit/waivio/issues/5960)
- [editor / predictions] on mobile there are word predictions, if you type not in the very last line, then when you click on a word, the cursor will move to the next line after filling in the word [#4363](https://github.com/Waiviogit/waivio/issues/4363)
- [editor / hashtags] if the hashtag name contains capital letters, the search does not work [#7379](https://github.com/Waiviogit/waivio/issues/7379)
- [editor / video] Add video highlighting before deletion, similar to how it works for images: on the first Backspace press, the video should be highlighted, and on the second press, it should be deleted. [#7462](https://github.com/Waiviogit/waivio/issues/7462)
- [editor / lists] Objects will be on a new line in the preview if they were added to the list format. [#7322](https://github.com/Waiviogit/waivio/issues/7322)
- [editor / table] if the table is inserted as the first element, it is impossible to insert a row or type anything before it. If there is no other solution, then you can, as with the pictures, add an empty row before the table when creating it. [#7499](https://github.com/Waiviogit/waivio/issues/7499)
- [editor / hotkey] Add hotkey support for text formatting [#7393](https://github.com/Waiviogit/waivio/issues/7393)
- [editor / image] when copying a picture, it is inserted at the beginning of the post, and not at the cursor position [#7517](https://github.com/Waiviogit/waivio/issues/7517)
- Fix cursor around image [#7450](https://github.com/Waiviogit/waivio/issues/7450)
- Editor (new issue) [#5951](https://github.com/Waiviogit/waivio/issues/5951)
- [editor / publish] Redesign the "Ready to publish" and "Publish" buttons in the editor. [#7232](https://github.com/Waiviogit/waivio/issues/7232)
- [post / edit] Don't rewrite the host in the JSON metadata if the post was edited. This ensures the original post host is preserved for the correct canonical URL, even if the post was edited through a different social site or Waivio. [#6300](https://github.com/Waiviogit/waivio/issues/6300)
- Editor (new issue) [#5951](https://github.com/Waiviogit/waivio/issues/5951)
- [editor / table] Table format fixes [#7447](https://github.com/Waiviogit/waivio/issues/7447)
- [editor / preview] if there is an empty line before the title in the editor, then in the preview and in the published post the title will not be highlighted, but will be shown with ### symbols [#7375](https://github.com/Waiviogit/waivio/issues/7375)
- [editor / table] inside cells you can highlight a bold part of a line, make new lines, but when you switch to Preview (1) all this is lost. When you Reload (2) the timelines are lost, but the bold selection is preserved. [#7420](https://github.com/Waiviogit/waivio/issues/7420)
- [editor / table] tried to make a table in the 2nd column with pictures in the first. At first everything seemed to work, but if you reload, then adding pictures becomes very difficult (the table changes shape, etc.) [#7426](https://github.com/Waiviogit/waivio/issues/7426)
- [editor / tables] check the display of tables on mobile devices. And the margins on the edges can be reduced. [#7440](https://github.com/Waiviogit/waivio/issues/7440)
- [editor / markdown] Add the ability to copy-paste in the editor using markdown language, and ensure it is displayed correctly. [#7496](https://github.com/Waiviogit/waivio/issues/7496)
- [editor / hashtag] When typing hashtag, sometimes the correct value is replaced with the previous one. It feels like there are races and the old result comes later. This is a floating error. [#6699](https://github.com/Waiviogit/waivio/issues/6699)
- [publish / warning] Add warning text to the "This review meets all the technical requirements ..." modal window. [#7731](https://github.com/Waiviogit/waivio/issues/7731)
- [editor / URL] if you add a URL to the word on the right, the submit button is out of sight (1). And if you click outside the field and even continue typing, the field remains open (2). [#7803](https://github.com/Waiviogit/waivio/issues/7803)
- [editor / image] If you try to delete an empty line before a picture in the editor, instead of moving to the line above, the picture is selected. [#7804](https://github.com/Waiviogit/waivio/issues/7804)
- [editor / image] Add the ability to add a link to an image so that when the image is clicked, the user is redirected to the specified URL. [#7732](https://github.com/Waiviogit/waivio/issues/7732)
- [editor / images] Add ability to add image text attribution for images. [#7812](https://github.com/Waiviogit/waivio/issues/7812)
- [edit / image] When switching to post editing mode, the image disappears (it contained a link to an object that was recognized as an object) [#7908](https://github.com/Waiviogit/waivio/issues/7908)
- [editor / image] in Chrome browser when trying to paste a picture a message appears that it is loading, but nothing happens. Through +Photo everything works fine. [#7607](https://github.com/Waiviogit/waivio/issues/7607)
- [posts / Odyssey] Check Odyssey video integration in posts [#7993](https://github.com/Waiviogit/waivio/issues/7993)
- [editor / YT] When inserting a YT link at the end of a post, the ability to insert something after the video is lost. [#7929](https://github.com/Waiviogit/waivio/issues/7929)
- [editor / object] when adding an object, the cursor should remain on the same line, and not jump to the end of the post [#4084](https://github.com/Waiviogit/waivio/issues/4084)
- [editor / new tag] if you type a non-existent hashtag in the editor (for example, #raretag), then Enter stops working in this line (and even after the first space). [#3977](https://github.com/Waiviogit/waivio/issues/3977)
- [editor / copy-paste] format is broken when copying lists [#4111](https://github.com/Waiviogit/waivio/issues/4111)
- [editor / tables] if there is a bullet point list in the table, then the formatting is already destroyed in preview [#6389](https://github.com/Waiviogit/waivio/issues/6389)
- [Editor / Image] If the image is the first element in the post, then it is impossible to place the cursor in front of it to add text above it. [#6226](https://github.com/Waiviogit/waivio/issues/6226)
- [Editor / Bullets] if there is a bold highlight in the bullet point line, then the formatting in preview is destroyed [#6211](https://github.com/Waiviogit/waivio/issues/6211)
- [post / editing] The user complains that he can't publish changes to the post. Even if he changes one character, he can't click Publish from Preview. On other posts, publishing corrections works fine. [#7202](https://github.com/Waiviogit/waivio/issues/7202)