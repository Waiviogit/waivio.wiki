**Content:**
- [Backend documentation](https://github.com/Waiviogit/waivio/wiki/Object#backend-documentaion)
- [Object types](https://github.com/Waiviogit/waivio/wiki/Object#object-types)
- [How to create an object?](https://github.com/Waiviogit/waivio/wiki/Object#how-to-create-an-object)
- ["Create new object" modal window](https://github.com/Waiviogit/waivio/wiki/Object#create-new-object-modal-window)
  - [After an object was created](https://github.com/Waiviogit/waivio/wiki/Object#after-an-object-was-created)
- [Object page](https://github.com/Waiviogit/waivio/wiki/Object#object-page)
  - [Reviews](https://github.com/Waiviogit/waivio/wiki/Object#reviews)
  - [Gallery](https://github.com/Waiviogit/waivio/wiki/Object#gallery)
  - [Updates](https://github.com/Waiviogit/waivio/wiki/Object#updates)
  - [Followers](https://github.com/Waiviogit/waivio/wiki/Object#followers)
  - [Experts](https://github.com/Waiviogit/waivio/wiki/Object#experts)
- [Add updates](https://github.com/Waiviogit/waivio/wiki/Object#add-updates)
  - [via left sidebar](https://github.com/Waiviogit/waivio/wiki/Object#via-left-sidebar)
  - [via add button](https://github.com/Waiviogit/waivio/wiki/Object#via-add-button)
- [Objects type & updated. What updates can we add to a specific type of object?](https://github.com/Waiviogit/waivio/wiki/Object#objects-type--updated-what-updates-can-we-add-to-a-specific-type-of-object)
  - [Restaurant](https://github.com/Waiviogit/waivio/wiki/Object#restaurant)
  - [Dish / Drink](https://github.com/Waiviogit/waivio/wiki/Object#dish--drink)
  - [Hashtag](https://github.com/Waiviogit/waivio/wiki/Object#hashtag)
  - [Product](https://github.com/Waiviogit/waivio/wiki/Object#product)
  - [List](https://github.com/Waiviogit/waivio/wiki/Object#list)
  - [Page](https://github.com/Waiviogit/waivio/wiki/Object#page)
  - [Crypto](https://github.com/Waiviogit/waivio/wiki/Object#crypto)
  - [Service](https://github.com/Waiviogit/waivio/wiki/Object#service)
  - [Person](https://github.com/Waiviogit/waivio/wiki/Object#person)
  - [Business](https://github.com/Waiviogit/waivio/wiki/Object#business)
  - [Place](https://github.com/Waiviogit/waivio/wiki/Object#place)
  - [Indices](https://github.com/Waiviogit/waivio/wiki/Object#indices)
  - [Commodity](https://github.com/Waiviogit/waivio/wiki/Object#commodity)
  - [Currency](https://github.com/Waiviogit/waivio/wiki/Object#currency)
  - [Stocks](https://github.com/Waiviogit/waivio/wiki/Object#stocks)
  - [App](https://github.com/Waiviogit/waivio/wiki/Object#app)
  - [Currencies](https://github.com/Waiviogit/waivio/wiki/Object#currencies)
  - [Company](https://github.com/Waiviogit/waivio/wiki/Object#company)
  - [Organization](https://github.com/Waiviogit/waivio/wiki/Object#organization)
  - [Hotel](https://github.com/Waiviogit/waivio/wiki/Object#hotel)
  - [Motel](https://github.com/Waiviogit/waivio/wiki/Object#motel)
  - [Resort](https://github.com/Waiviogit/waivio/wiki/Object#resort)
  - [B&B](https://github.com/Waiviogit/waivio/wiki/Object#bb)
  - [Car](https://github.com/Waiviogit/waivio/wiki/Object#car)
  - [Test](https://github.com/Waiviogit/waivio/wiki/Object#test)
  - [Widget](https://github.com/Waiviogit/waivio/wiki/Object#widget)
  - [Newsfeed](https://github.com/Waiviogit/waivio/wiki/Object#newsfeed)
- [Updates field for back-end (names)](https://github.com/Waiviogit/waivio/wiki/Object#updates-field-for-back-end-names)
- [Important moments](https://github.com/Waiviogit/waivio/wiki/Object#important-moments)


***
-  the post was linked to another object via a comment. The author hides this comment, however, the linking hasn't been lost [#2864](https://github.com/Waiviogit/waivio/issues/2864)

Object - it is a special construction, as tag but with different types 

# Backend documentaion
Swagger Object Bot https://waivio.com/objects-bot/docs/#/object/post_objects_bot_append_object

Swagger API https://waivio.com/api/docs/#/wobject

Document with detailed information https://github.com/Waiviogit/objects-bot/blob/dev/docs/DetailsObjectFields.md

# OBJECT TYPES:

* list
* page
* [product](https://github.com/Waiviogit/waivio/wiki/Object-type:-Product) 
* [book](https://github.com/Waiviogit/waivio/wiki/Object-type:-Book)
* business
* person
* [hashtag](https://github.com/Waiviogit/waivio/wiki/Object-type:-Hashtag)
* newsfeed
* widget
* webpage
* map
* shop
* affiliate program
* [restaurant](https://github.com/Waiviogit/waivio/wiki/Object-type:-Restaurant)
* dish
* drink
* service
* place
* company
* organization
* app
* crypto
* indices
* commodity
* currency
* stocks
* currencies
* hotel
* motel
* resort
* b&b
* car
* test

# How to create an object?
- In editor link "Create new object" - after clicking ["Create new object"](https://github.com/Waiviogit/waivio/wiki/Object#create-new-object-modal-window) modal window opens
- or by clicking on one of the types in the right sidebar "Create new object" after clicking ["Create new object"](https://github.com/Waiviogit/waivio/wiki/Object#create-new-object-modal-window) modal window opens with blocked type selected

![2021-09-23_13-31](https://user-images.githubusercontent.com/67378322/134492514-87a1a52b-cac5-409d-ba1f-435359748df1.png)


# "Create new object" modal window
|||
|---|---|
|`TITLE`|Create new object|
|`CLOSE`|button to close window|
|`NAME`|input field for object name. <br>Label: Name<br>Placeholder: "Enter name".|
|`NAME_STYLE`|selecte the object name style. Options: <ul><li>Sentence case.</li><li>lowercase</li><li>UPPERCASE</li><li>Capitalize Each Word</li><li>tOGGLE cASE</li></ul>|
|`LANG`|dropdown for selecting [language](https://github.com/Waiviogit/waivio/wiki/Languages). By default, English. Label: Language|
|`TYPE`|dropdown for selection [object type](https://github.com/Waiviogit/waivio/wiki/Object#object-types). Label: Type. Placeholder: Select type|
|`LIKE`|checkbox with user-like, by default active. Without like, you can create an object. If the checkbox is inactive, an error under the checkbox appears "You need to like these updates to take effect"|
|`SLIDER`|slider for choosing the strength of the voice. By default, it is pulled up from the default settings of the user's [voting power](https://github.com/Waiviogit/waivio/wiki/Settings)|
|`PRICE`|Your vote will be worth ${number} (min. $0.001 in WAIV token) <br>______<br>The value of the voice strength is pulled from the slider|
|`DESCRIPTION`|Object updates are posted by Waivio Bots in order to avoid technical posts in user feeds and spending limited resource credits on multiple posts by users, authors are required to upvote updates with voting power that should generate an equivalent of at least $0.001 in WAIV token to ensure validity of the posted content. Users receive 70% of author rewards in addition to standard curation rewards.|
|`FOLLOW`|checkbox for automatic object subscription. By default, inactive |
|`NOTE`|Stay informed about object updates submitted by other users|
|`CONFIRM`|button to confirm action, and create an object|

![image](https://github.com/Waiviogit/waivio/assets/67378322/ebd1bf15-82c6-4266-8d9e-f2ea947d1d9e)


## After an object was created 
- Object card is displayed in editor 
- Object name is displayed in content field
- Notification about success "Object has been created and saved to HIVE blockchain, in a few minutes it will be available in search." 
- After creating an object, automatic updates are added to the object. For a restaurant, it's 9: tag categories - Good For, Feature, Cuisine; ratings - Food, Ambience, Value, Service; gallery album - Photos; (+ album Related - in this album, pictures are pulled from posts where there is this object)

![image](https://user-images.githubusercontent.com/67378322/225897889-6923e1d1-9f6d-4562-929e-e0d718f1e7b1.png)





# Object page
|||
|---|--|
||**HEADER**|
|`AVATAR`|object avatar. <=15 mb (JPG, GIF or PNG), in playback mode, the image can be enlarged / reduced. When you click on `AVATAR`, the image view mode opens. By default, standard picture <br>![2021-09-23_15-24](https://user-images.githubusercontent.com/67378322/134506112-d78a17b6-d144-4bd1-9e61-0dc35825a538.png)|
|`BACKGROUND`|object background|
|`NAME`|object name|
|`TITLE`|object title|
|`TYPE`|object type|
|`EXPERTISE`|object expertise. When calculating expertise, both WAIV and HIVE must be considered|
|`FOLLOW`|"Follow" button to subscribe to an object|
|`EDIT`|button to edit the object. After clicking, fields for editing and adding open, the button changes to "View"|
|`HEART`|button to add/remove the user administrative authority to the obejct. Alt text - "Add to my shop" / "Remove from my shop".|


## Reviews
A place to display posts and threads associated with this object.
|||
|--|--|
|`SUBMENU`|Submenu includes of 2 tabs: <ul><li>Posts - all posts and reviews;</li><li>Threads - discussions about the object.</li></ul>|
|`LINK_ADD`|"Write a new review" link to editor with title "Review: {objectName}, link in the post body and active object card|
|`LINK_BE_THE_FIRST`|"Be the first to write a review" the same as `LINK_ADD`|
|`POSTS`|regular news feed with posts where this object is linked|

![image](https://github.com/Waiviogit/waivio/assets/67378322/d41fbb09-f8f4-4553-9f07-f725516681dd)


## Gallery
A place to display all images and albums associated with the object.
|||
|---|---|
|`LINK_ADD`|"Add new album" link to modal window "Add new album"|
|`PHOTOS`|"Photos" default album|
|`RELATED`|"Related" default album for images from posts where this object is. User can't add images on this album|
|`EMPTY_TEXT`|User can't add images on this album <br>_________<br> After clicking on album, if the album is empty, the user sees this message|
|`BACK_LINK`|"Back to albums" - link back to all albums|
|`ADD_IMAGE`|"Add new image" link to add images in album. After clicking, "Add new image" modal window is opened|

||modal window "**Add new album**"|
|---|---|
|`TITLE`|Add new album|
|`CLOSE`|button to close modal window|
|`FIELD`|field to enter album name|
|`CREATE`|"Create" button to create an album|

![image](https://user-images.githubusercontent.com/67378322/226545811-3b205ba2-f7df-4bcf-b227-797b715c5c26.png)

![image](https://user-images.githubusercontent.com/67378322/226546357-c2eacba2-6fd7-45dc-8267-d90cbf5b7656.png)



## Updates
A place where posts are displayed, and you can add updates.
|||
|---|--|
||**TOP_MENU**|
|`UPDATE_FILTERS`|filter by update type. "All updates" - by default|
|`LANG_FILTER`|filter by language for which the update was created|
|`ADD_BUTTON`|"Add" button to create updates for the object. After clicking, a modal window opens to add updates.|
||**FEED**|
|`SORTS`|Sort by: <ul><li>RECENCY</li><li>VOTE COUNT</li><li>APPROVAL</li></ul>|
|`POSTS`|posts are displayed as usual|
||**POST**|
|`AVATAR`|avatar of the user who added the update|
|`NAME`|name of the user who added the update|
|`EXPERTISE`|expertise of the user who added the update|
|`TIME`|time when update was added|
|`TITLE`|update category|
|`BODY`|details about update|
|`APPROVAL`|the percentage of approval for the update|
|`VOTE_COUNT`|approval weight|
|`APPROVE`|the button works as a like button. The user puts his approval on the update|
|`REJECT`|the button works as a dislike (or flag) button. The user puts his reject on the update|
|`PAYOUT`|the amount the post earned|
|`COMMENT`|comments count and opens comments list|
|`COMMENT_BLOCK`|block to write a  comment|

- [object / updates] sort updates filters alphabetically A..Z [#4761](https://github.com/Waiviogit/waivio/issues/4761)

![2021-09-27_15-01_photo-resizer ru](https://user-images.githubusercontent.com/67378322/134904252-d709fb95-fe95-4181-8555-8e3914892dbb.png)


## Followers
A place to display the subscribers of the object
|||
|---|--|
|`SORTS`|Sort by: <ul><li>Recency - the most recent subscriber is displayed at the top</li><li>Rank - by expertise, by default (weight)</li><li>A..Z - alphabetically</li><li>Followers - by the number of subscribers</li></ul> <br> If the object doesn't have followers, "This list is empty" is displayed <br>![2021-09-27_15-32_photo-resizer ru](https://user-images.githubusercontent.com/67378322/134908748-fa63bbc8-c5c3-4bcc-81aa-f9b1fb50b45c.png) |
|`USER_CARD`|User card consist of:<ul><li>avatar</li><li>name</li><li>expertise</li><li>followers</li><li>"Follow" button</li></ul>|

## Experts
A place to display the experts of the object
|||
|---|--|
|`SORTS`|Sort by: <ul><li>Recency - the most recent subscriber is displayed at the top</li><li>Rank - by expertise, by default (weight)</li><li>A..Z - alphabetically</li><li>Followers - by the number of subscribers</li></ul> <br> If the object doesn't have followers, "This list is empty" is displayed|
|`USER_CARD`|User card consist of:<ul><li>avatar</li><li>name</li><li>expertise</li><li>followers</li><li>"Follow" button</li></ul>|


# Add updates
After creating an object, the user can add updates. That is, choose the appearance for displaying the object such as avatar, name, description, etc.
Updates can be created only if user has enough vote value in waiv, at least $0.001, or user in whitelist. The slider is always displayed in the modal update window. When opening the modal, the voice is automatically substituted with the smallest voice to match 0.001. Guest users can add updates, it's free for them and does not depend on the vote power (since they do not have it). Modal window template. The same for all fields.
## via left sidebar
To add an update, you need:
1. Log in
2. Open an object (for example, an object with restaurant type)
3. Click "Edit"

![2021-10-12_11-00](https://user-images.githubusercontent.com/67378322/136916155-7256ae7e-d0e7-45cc-8f0b-37022c5722d6.png)

**Expected result:** Fields to add are displayed
![2021-10-12_11-01](https://user-images.githubusercontent.com/67378322/136916995-f2407b6e-284a-49e3-8735-1d5934d16a93.png)

## via add button
1. Log in
2. Open an object (for example, an object with restaurant type)
3. Open Update tab
4. Click on "Add" button
![2021-10-29_14-42](https://user-images.githubusercontent.com/67378322/139428748-befdef86-af80-4f92-be2a-e632c60e556f.png)

Also, you can choose in drop-down and click "Add" button
![2021-10-29_14-46](https://user-images.githubusercontent.com/67378322/139429098-5590d899-c470-4c72-9f9a-5ad884c3ff17.png)


# Objects type & updated. What updates can we add to a specific type of object?
Google table https://docs.google.com/spreadsheets/d/1gioaMYWbU-sO-c8Qz_ZrO_xQBW72KF_Q4Qmt8nvwOTY/edit?usp=sharing
## Restaurant
* Parent

MENU
* Menu item
* Menu sorting

MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Gallery item
* Price
* Hours
* Address
* Map
* Website
* Phone
* Email
* Social links
* Company ID

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Dish / Drink
* Parent

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Gallery item
* Price

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Hashtag
ABOUT
* Name
* Description

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Status
* Authority

## Product
* Parent

NAVIGATE
* Gallery item
* Price
* Options
* Department

MENU
* Menu item
* Menu sorting

MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Website
* Weight
* Dimensions
* Manufacturer
* Brand
* Merchant
* Features
* Product ID
* Group ID

CONNECT
* Related
* Add-on
* Similar

REVIEWS
* Pin
* Remove

SETTING
* Avatar
* Title
* Background
* Status
* Authority

## List
* Parent

ABOUT
* Name
* Description
* Tag category
* Tag
* Gallery item
* Website

LIST
* Menu sorting

REVIEWS
* Pin
* Remove

SETTING
* Avatar
* Title
* Background
* Status
* Authority

## Page
* Content (Field where user writes a content)
* Parent

ABOUT
* Name
* Description
* Tag category
* Tag
* Gallery item
* Website

REVIEWS
* Pin
* Remove

SETTING
* Avatar
* Title
* Background
* Status
* Authority

## Crypto
* Parent

MENU
* Menu item
* Menu sorting

MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Tag category
* Tag
* Gallery item
* Website
* Social links

REVIEWS
* Pin
* Remove

SETTING
* Avatar
* Title
* Background
* Status
* Authority

## Service
* Parent

NAVIGATE
* Gallery item
* Price
* Options
* Department

MENU
* Menu item
* Menu sorting

MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Website
* Phone
* Email
* Social links
* Product ID
* Group ID

CONNECT
* Related
* Add-on
* Similar

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority


## Person
* Parent

MENU
* Menu item
* Menu sorting

MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Tag category
* Tag
* Gallery item
* Price
* Hours
* Address
* Map
* Website
* Phone
* Email
* Social links
* Product ID

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Business
* Parent

MENU
* Menu item
* Menu sorting

MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Gallery item
* Price
* Hours
* Address
* Map
* Website
* Phone
* Email
* Social links
* Company ID

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Place
* Parent

MENU
* Menu item
* Menu sorting

MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Gallery item
* Price
* Hours
* Address
* Map
* Website
* Phone
* Email
* Social links
* Company ID

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Indices
* Parent

MENU
* Menu item
* Menu sorting

MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Gallery item
* Price
* Hours
* Address
* Map
* Website
* Phone
* Email
* Social links
* Company ID

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Commodity
* Parent

MENU
* Menu item
* Menu sorting

MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Gallery item
* Price
* Hours
* Address
* Map
* Website
* Phone
* Email
* Social links

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Currency
* Parent

MENU
* Menu item
* Menu sorting

MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Gallery item
* Price
* Hours
* Address
* Map
* Website
* Phone
* Email
* Social links

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Stocks
* Parent

MENU
* Menu item
* Menu sorting

MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Gallery item
* Price
* Hours
* Address
* Map
* Website
* Phone
* Email
* Social links

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## App
* Parent

MENU
* Menu item
* Menu sorting

MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Gallery item
* Price
* Hours
* Address
* Map
* Website
* Phone
* Email
* Social links

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Currencies
* Parent

MENU
* Menu item
* Menu sorting

MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Gallery item
* Price
* Hours
* Address
* Map
* Website
* Phone
* Email
* Social links

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Company
* Parent

MENU
* Menu item
* Menu sorting

MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Gallery item
* Price
* Hours
* Address
* Map
* Website
* Phone
* Email
* Social links
* Company ID

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Organization
* Parent

MENU
* Menu item
* Menu sorting

MENU(LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Gallery item
* Price
* Hours
* Address
* Map
* Website
* Phone
* Email
* Social links
* Company ID

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Hotel
* Parent

MENU
* Menu item
* Menu sorting

MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Gallery item
* Price
* Hours
* Address
* Map
* Website
* Phone
* Email
* Social links
* Company ID

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Motel
* Parent

MENU
* Menu item
* Menu sorting

MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Gallery item
* Price
* Hours
* Address
* Map
* Website
* Phone
* Email
* Social links
* Company ID

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Resort
* Parent

MENU
* Menu item
* Menu sorting

MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Gallery item
* Price
* Hours
* Address
* Map
* Website
* Phone
* Email
* Social links
* Company ID

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## B&B
* Parent

MENU
* Menu item
* Menu sorting

MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Gallery item
* Price
* Hours
* Address
* Map
* Website
* Phone
* Email
* Social links
* Company ID

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Car
* Parent

MENU
* Menu item
* Menu sorting
MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Gallery item
* Price
* Hours
* Address
* Map
* Website
* Phone
* Email
* Social links

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Test
* Parent

MENU
* Menu item
* Menu sorting

MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Gallery item
* Price
* Hours
* Address
* Map
* Website
* Phone
* Email
* Social links

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Widget
* Parent

WIDGET
* Form (new form update, from back - widget)

ABOUT
* Name
* Description
* Tag category
* Tag
* Gallery item
* Website

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Newsfeed
* Parent

NEWSFEED
* News filter (new news filter, from back - newsFeed)

ABOUT
* Name
* Description
* Tag category
* Tag
* Gallery item
* Website

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Book
* Parent

NAVIGATE
* Gallery item
* Price
* Options
* Department

MENU
* Menu item
* Menu sorting

MENU (LEGACY)
* List
* Page
* Button
* News filter
* Blog
* Form

ABOUT
* Name
* Author
* Publisher
* Description
* Ratings
* Tag category
* Tag
* Website
* Reading age
* Language
* Publication date
* Print length
* Weight
* Dimensions
* Product ID
* Group ID

CONNECT
* Related
* Add-on
* Similar

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Shop
* Parent

ABOUT
* Name
* Description
* Gallery item

SHOP
* Shop filter

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Webpage
(* Webpage)
* Parent

ABOUT
* Name
* Description
* Tag category
* Tag
* Gallery item
* Website

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

## Map
MAP
* Map list
* Map areas
* Desktop view
* Mobile view
* Object types
* Map tags

ABOUT
* Name
* Description
* Tag category
* Tag
* Gallery item
* Website

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority


## Affiliate program
* Parent

ABOUT
* Name
* Description
* Ratings
* Tag category
* Tag
* Gallery item

AFFILIATE
* Affiliate button
* Product ID type
* GEO area
* URL template
* Affiliate code

REVIEWS
* Pin
* Remove

SETTINGS
* Avatar
* Title
* Background
* Status
* Authority

# Updates field for back-end (names)

|Front-name|exposedFields|
|-|-|
|Parent|parent|
|List|listItem|
|Page|menuPage|
|Button|button|
|News filter|newsFilter|
|News filter (new)|newsFeed|
|Blog|blog|
|Form|form|
|Form (new)|widget|
|Custom sorting|sortCustom|
|Name|name|
|Description|description|
|Ratings|rating|
|Tag category|tagCategory|
|Tag|categoryItem|
|Gallery item|galleryItem|
|Price|price|
|Hours|workTime|
|Address|address|
|Map|map|
|Website|website|
|Phone|phone|
|Email|email|
|Social links|link|
|Avatar|avatar|
|Title|title|
|Background|background|
|Status|status|
|Authority|authority|
|Company ID|companyId|
|GroupId|groupId|
|Product ID|productId|
|Dimensions|dimensions|
|Weight|productWeight|
|Options|options|
|Departments|departments|
|Merchant|merchant|
|Manufacturer|manufacturer|
|Brand|brand|
|Features|features|
|Gallery album|galleryAlbum|
|Pin|pin|
|Remove|remove|
|Delegation|delegation|

Additional: 
galleryAlbum




Language priority:
```
exports.LANGUAGES_POPULARITY = [
  { lang: 'en-US', score: 1 },
  { lang: 'zh-CN', score: 2 },
  { lang: 'es-ES', score: 3 },
  { lang: 'ar-SA', score: 4 },
  { lang: 'pt-BR', score: 5 },
  { lang: 'ms-MY', score: 6 },
  { lang: 'fr-FR', score: 7 },
  { lang: 'ja-JP', score: 8 },
  { lang: 'ru-RU', score: 9 },
  { lang: 'de-DE', score: 10 },
  { lang: 'uk-UA', score: 11 },
];
```

***
When opening an object, the tab that opens by default may vary:
* if the object does not have any menu items (the first of which opens in the middle column) and there are no reviews, then it makes sense to open Description in it

* If object has list / page (1st place), list is opened instead of Review tab.

* If object has custom sorting, object which the first is opened instead of Review tab.

* If button / form - Review

* If news filter - new filter

* If news blog - blog

* If object type hashtag - Review tab, mobal version

* Ussualy, About tab is opened in mobal version

## Library
https://www.npmjs.com/package/@waivio/objects-processor


## Additional information

* If admin or owner on waivio muted some user, so we should not consider his vote for object updates and this also applies to websites. So the objects look the same on waivio and websites.

* if there is no field in the interface language, then it must be taken from others, starting with English and further according to the popularity of languages. [#4581](https://github.com/Waiviogit/waivio/issues/4581)

* We need to economize user vote power when user rejects the updates [#5292](https://github.com/Waiviogit/waivio/issues/5292)

* Add pictures (gallery item, avatars etc.) from clipboard [#5288](https://github.com/Waiviogit/waivio/issues/5288)

* Open image editor for a picture, that was pasted from the clipboard and from user device (for avatar field) [#5350](https://github.com/Waiviogit/waivio/issues/5350)

* Image editor: The background should be filled with white. [#5402](https://github.com/Waiviogit/waivio/issues/5402)

* Fix the display of the avatar in the carousel and display another picture if user click on avatar [#5444](https://github.com/Waiviogit/waivio/issues/5444)

* It is necessary to open the first menuItem when opening the object page (add functionality like for the old list, page, etc.) [#5230](https://github.com/Waiviogit/waivio/issues/5230)

* [object / remove] if the post is no longer shown on the object, then the photos from this post should not be shown in the Related photo gallery [#5058](https://github.com/Waiviogit/waivio/issues/5058)

* Change beneficiary for updates bot reward to waivio.updates [#5689](https://github.com/Waiviogit/waivio/issues/5689)

* Remove notification error when adding update [#5649](https://github.com/Waiviogit/waivio/issues/5649)

* [object / updates] the site owner is trying to reject the link to the "Light Roast Drinks" list. The updates list does not say that it has already rejected, however, when trying to reject, it gets an error that it has already voted this way (which is correct). [#5562](https://github.com/Waiviogit/waivio/issues/5562) - if this error has occurred, we send custom_json

* [object / description] if the object does not have any menu items (the first of which opens in the middle column) and there are no reviews, then it makes sense to open Description in it in order not to leave the middle column empty. [#5205](https://github.com/Waiviogit/waivio/issues/5205)

* Add white background for picture in light-box and carousel [#5484](https://github.com/Waiviogit/waivio/issues/5484)

* [object / field] on this object, the avatar field is shown as rejected. However, the vote is on approve. [#5837](https://github.com/Waiviogit/waivio/issues/5837) - The Hive engine parser lags a few blocks behind the regular hive parser to avoid a situation where both wrote it at the same time

* [update / reject] cont 2256: the user added a new avatar on the product, and the old one was rejected. Voice recorded as -99.99% [#5604](https://github.com/Waiviogit/waivio/issues/5604)

* [updates / no votes] if update does not have an Approve vote, then it should still be considered Approved by the author. Many of our updates do not have a confirmation voice from the author. When switching the social.gifts site to owner mode (only updates made by admins are taken into account), many such situations appeared. [#6136](https://github.com/Waiviogit/waivio/issues/6136)

* [relisted object / posts] If the object has the relisted status (it links to another object), then you need to pull all the posts of the relisted object to the new one. [#5613](https://github.com/Waiviogit/waivio/issues/5613)

* [new objects / list] update the list of object types: 1. widget with a small letter, 2. sorting, 3. to show more show 15 types. [#6052](https://github.com/Waiviogit/waivio/issues/6052)

* [lists / loading] when lists load slowly, the message “This list is empty” is displayed, but there should be a loading icon. Otherwise it confuses users. [#6281](https://github.com/Waiviogit/waivio/issues/6281)

* [objects / heart] By analogy with products, add hearts to all other types of objects (Add to favorites) [#6180](https://github.com/Waiviogit/waivio/issues/6180)

* [objects / descriptions] on objects when a description is shown in the central column (in the absence of reviews), the Reviews menu item should not be active. [#6258](https://github.com/Waiviogit/waivio/issues/6258)

* [objects / updates] similar to 3573: Repeated problems with displaying updates on objects [#6294](https://github.com/Waiviogit/waivio/issues/6294) -> If there is a problem, updates will be provided, but without any rewards.

* [objects / updates] fix message to say "No updates found", no link required. [#6295](https://github.com/Waiviogit/waivio/issues/6295)

* [object / expertise] di: If a post is linked by a comment to an object, then likes within the following 7 days will grant expertise to the author of the post and to those who liked the posts. [#6553](https://github.com/Waiviogit/waivio/issues/6553)

* [sites / object linking] Add custom domain parsing when a post is linked to an object through comments, ensuring successful linking. [#6572](https://github.com/Waiviogit/waivio/issues/6572)

* [updates / vote] Ignore negative votes for updates [#6649](https://github.com/Waiviogit/waivio/issues/6649)

* [system bots / vote power] Add a fix for the system updates bot: If a bot's voice power drops below 75% during import, it should be skipped and not publish updates until the power is restored. For regular users, the threshold is 70%. [#6661](https://github.com/Waiviogit/waivio/issues/6661)

* [updates / min vote] Reduce min vote power by one order of magnitude (to 0.0001 - usual users, and 0.00001 - whitelist users) [#6644](https://github.com/Waiviogit/waivio/issues/6644)

* Add possibility to request objects within site context [#6721](https://github.com/Waiviogit/waivio/issues/6721)

* [social.gifts / edit] For admins, the Edit button should also be shown on other types of objects, for example, Page, etc. There may be a different consensus on the site (from Waivio.com) and it’s much easier for admins. #6670

* Create documentation for objects [#6720](https://github.com/Waiviogit/waivio/issues/6720)

* [business / posts] Business object post feed should include posts that mention the Hive account specified in the Hive or HBD wallet address field. [#6767](https://github.com/Waiviogit/waivio/issues/6767)

* [images / border] Add borders to images in the descriptions of products, businesses, restaurants, lists and posts [#6899](https://github.com/Waiviogit/waivio/issues/6899)

* [person / wallet address] Person object post feed should include posts that mention the Hive account specified in the Hive or HBD wallet address field. (and for restaurant, business)

* [object / updates] All updates (Supposed updates: Tag categories, Ratings) should be made by a user, not the default account, when the user manually creates an object [#6950](https://github.com/Waiviogit/waivio/issues/6950)

* [business / menu] the order of the buttons (menu items) should not change when switching to edit mode [#7031](https://github.com/Waiviogit/waivio/issues/7031)

* [objects / pin] You need to check and put a heart if there is none, if the user pins the post on the recipe (or other objects).
[#6994](https://github.com/Waiviogit/waivio/issues/6994)

* [social.gifts / description] on product, business, link, when displaying description, photos from the gallery are selected. The weight of the collected votes must be taken into account there. There should also be order with tags. [#6863](https://github.com/Waiviogit/waivio/issues/6863)

* [social links / TikTok] Add posts to an object's feed if the post includes one of its social links, specifically TikTok. For person, business, restaurant. [#7111](https://github.com/Waiviogit/waivio/issues/7111)

* [gallery / related] in the slideshow, when showing Related pictures, give the option not only to make the picture an avatar, but also to add this picture to any of the existing albums, in particular Photos (standard). [#6794](https://github.com/Waiviogit/waivio/issues/6794)

* [new object / expertise] at a newly created facility, the examination should be zero [#6855](https://github.com/Waiviogit/waivio/issues/6855)

* [posts / links] if the post is written on social.gifts and it uses links to this social.gifts site, then when shown on Waivio many links open objects on the reviews pages instead of the content part. You should also check other types of objects. [#7157](https://github.com/Waiviogit/waivio/issues/7157)

* Fix image URL for new image format for .avif [#7268](https://github.com/Waiviogit/waivio/issues/7268)

* [objects / company ID] Add a company ID for restaurants and businesses that were added manually and have a map. [#7128](https://github.com/Waiviogit/waivio/issues/7128)

* [expertise / real] Replace the expertise with a new one that accurately reflects the objects the user is writing about, such as the user's real expertise, excluding curator votes. [#7109](https://github.com/Waiviogit/waivio/issues/7109)

* [edit / base object] Add 'Edit' button for base object on social sites. [#7329](https://github.com/Waiviogit/waivio/issues/7329)

* [social.gifts / base obj] if a site contains a link to the base object of this site, then the transition should be to the first page of the site [#7369](https://github.com/Waiviogit/waivio/issues/7369)

* [social.gifts / objects] when editing objects on social.gifts sometimes you need to reference other objects and their search should not be limited to hearted [#7402](https://github.com/Waiviogit/waivio/issues/7402)

* social.gifts / compliance] According to FTC requirements, all affiliate links must be accompanied by a disclosure notice: "Affiliate Link" / "Earns commissions on purchases". [#7540](https://github.com/Waiviogit/waivio/issues/7540)

* Show an error pop-up when RC is low or if any other issues occur with the request, and revert the heart state or action to the previous state for guests and Hive users. This ensures the user is informed of the error and the action doesn’t appear successful if it was actually canceled due to such issues. [#7547](https://github.com/Waiviogit/waivio/issues/7547)

* [updates / heart] The heart icon appears outdated in the modal windows for adding object updates (e.g., when adding an object to a list, etc. [#7642](https://github.com/Waiviogit/waivio/issues/7642)

* [object / search] if you take the URL of the page object and use it to search in the mode of adding new objects to the list, then a lot of garbage is shown. If you remove "page", then everything will be Ok. [#7242](https://github.com/Waiviogit/waivio/issues/7242)

* [guest / updates] having problems calculating power for guest account (mana 100% + whitelisted) can't add update to object. [#7723](https://github.com/Waiviogit/waivio/issues/7723)

* [objects / updates] in this example a new value is added to the object for the Name field, after a long wait the Updates list is empty. If you reload, the updates will appear. [#7597](https://github.com/Waiviogit/waivio/issues/7597)

* [object / updates] when adding an update (in this case, an avatar), the middle column goes to Updates, but then it takes a long time to load and appears empty. I would also like to speed up the process. [#7628](https://github.com/Waiviogit/waivio/issues/7628)

* [avatars / animated gifs] If you paste an animated GIF into the avatar add dialog, it becomes static. If you paste it directly into the editor, it remains animated and then, using the image URL, you can get an animated avatar. You need to fix the dialog. [#7637](https://github.com/Waiviogit/waivio/issues/7637)

* [product / options] the product had the Color:Black option, reject it, to add the same option, but with a picture. The dialog continues to give an error that the parameter with such a value still exists, although it is rejected. [#7786](https://github.com/Waiviogit/waivio/issues/7786)

* [objects / remove] Restore the remove option in the three-dot menu for posts on objects. [#7845](https://github.com/Waiviogit/waivio/issues/7845)

* [social.gifts / avatar] The list continues to show the old avatar, which the site owner replaced with a new one, and even rejected it. [#7855](https://github.com/Waiviogit/waivio/issues/7855)

* [business / reviews] on the business all reviews are collected, where there is a link to their Hive account, but there are many reviews, where there is a web link to their page on Distriator. [#7843](https://github.com/Waiviogit/waivio/issues/7843)

* [reject / delays] The response time to Reject voice updates has increased dramatically. The most annoying thing is that when you click the Reject link, nothing happens for several seconds [#7957](https://github.com/Waiviogit/waivio/issues/7957)

* Create a new library for managing objects
[#7445](https://github.com/Waiviogit/waivio/issues/7445)

* Images from the post are not added to the related album of objects that was connected to the post via comments [#7415](https://github.com/Waiviogit/waivio/issues/7415)

* [new page / reject] on a new page, after publishing the page content on the network, update is shown as rejected. Most likely the error is floating. [#6109](https://github.com/Waiviogit/waivio/issues/6109)

* [social.gifts / #reviews] Adding #reviews to the end of the URL instead of going to Reviews breaks the review feed and shows messages that are not relevant to the business. [#8029](https://github.com/Waiviogit/waivio/issues/8029)