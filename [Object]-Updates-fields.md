* [Parent page](https://github.com/Waiviogit/waivio/wiki/%5BObject%5D-General-info-about-update-request)

* Main modal windows details [Add update object modal window. Main template](https://github.com/Waiviogit/waivio/wiki/Add-update-object-modal-window.-Main-template)

***


Field:
```
field {
    name: "parent",
    body: "nbj-test",
    locale: "en-US"
}
```


Information about update.
<br>Field type: object.
* name - name of field. Field type: string;
* body - value of field. Field type: string;
* locale - locale of field (en-US etc.). Field type: string.


|Field Name<br>+Details|Example Value (in JSON)|Description|
|--|--|---|
|[`parent`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Parent)|`field {` <br>`name: "parent",`<br>`body: "nbj-test",` <br>`locale: "en-US"`<br>`}`|`body` - object permlink|
|# **Block**| **MENU**|
|[`menuItem`](https://github.com/Waiviogit/waivio/wiki/Object-field:-List) (List)|`field {` <br>`name: "menuItem",`<br>`body: "{\"title\":\"new item\",`<br>`        \"style\":\"highlight\",`<br>`        \"linkToObject\":\"mor-test-list-not-bad-advice\"}",`<br>`locale: "en-US"`<br>`}`|<br>`body` - all information about menu item (title, style, object link, image).|
|[`sortCustom`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Custom-sorting) (new Menu sorting)|`field {` <br>`name: "sortCustom",`<br>`body: "[\"dfr-test-page-id17080903\",\"vhi-test-list-2\"]",` <br>`locale: "en-US"`<br>`}`|`body` - array with object permlinks|
|# **Block**| **MENU (LEGACY)**|
|[`listItem`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Menu-item)|`field {` <br>`alias: "test list"` <br> `type: "menuList"` <br>`name: "listItem",`<br>`body: "nbj-test",` <br>`locale: "en-US"`<br>`}`|`alias` - list title. Field type: string<br>`body` - object permlink <br> `type` - listItem has 2 types: menuList, menuPage. For list should be "menuList" type|
|[`listItem`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Page) (Page)|`field {` <br>`alias: "test page"` <br> `type: "menuPage"` <br>`name: "listItem",`<br>`body: "dfr-test-page-id17080903",` <br>`locale: "en-US"`<br>`}`|`alias` - page title. Field type: string<br>`body` - object permlink <br> `type` - listItem has 2 types: menuList, menuPage. For page should be "menuPage" type|
|[`button`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Button)|`field {` <br>`name: "button",`<br>`body: "{\"title\":\"Button\", \"link\":\"https://waiviodev.com/object/vvr-floret\"}",` <br>`locale: "en-US"`<br>`}`|`body` - include information about title and link|
|[`newsFilter`](https://github.com/Waiviogit/waivio/wiki/Object-field:-News-filter)|`field {` <br>`name: "newsFilter",`<br>`body: "{\"allowList\":[[\"lqd-test-rest-id04071600\", \"yht-test-rest-id27071652\"], [\"nbj-test\"]], \"ignoreList\":[\"lac-closed-panda\"], \"typeList\":[\"restaurant\"]}",` <br>`locale: "en-US"`<br> `title: "News"` <br>`}`|`body` - include information about news filter rules: allowList, ignoreList, typeList. This field includes object permlinks |
|[`blog`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Blog)|`field {` <br>`name: "blog",`<br>`body: "daine-cherry",` <br>`locale: "en-US"`<br> `blogTitle: "Blog"` <br>`}`|`body` - username, `blogTitle` - title for blog|
|[`form`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Form)|`field {` <br>`name: "form",`<br>`body: "{\"formTitle\":\"Google form\", \"formColumn\":\"Middle\", \"formForm\":\"Link\", \"formLink\":\"https://u014064.stepform.io/034U7gF\"}",` <br>`locale: "en-US"`<br> `title: "Google form"` <br> `column: "Middle"` <br> `form: "Link"` <br> `link: "https://u014064.stepform.io/034U7gF"` <br>`}`|`body` - all info<br> `blogTitle` - title for blog <br>`column` - has 3 options: "Middle", "Middle + Right", "Entire Width" <br> `form` - has 2 option: "Link", "Widget" <br>`link` - link value or widget code |
|# **Block**| **ABOUT**|
|[`name`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Name)|`field {` <br>`name: "name",`<br>`body: "test rest",` <br>`locale: "en-US"`<br>`}`|`body` - object name|
|[`description`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Description)|`field {` <br>`name: "description",`<br>`body: "test description",` <br>`locale: "en-US"`<br>`}`|`body` - object description|
|[`rating`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Ratings)|`field {` <br>`name: "rating",`<br>`body: "Tasty",` <br>`locale: "en-US"`<br>`}`|`body` - rating name|
|[`tagCategory`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Tag-category)|`field {` <br>`name: "tagCategory",`<br>`body: "testing",` <br>`locale: "en-US"`<br>`}`|`body` - tag category name|
|[`categoryItem`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Tag) Tag|`field {` <br>`name: "categoryItem",`<br>`body: "testing",` <br>`locale: "en-US"`<br> `tagCategory: "testing",`<br>`id: "26050a17-760b-4ba6-9880-7ebd7947ae33"`<br>`}`|`body` - object permlink <br>`id` - ? <br>`tagCategory` - tag category permlink|
|[`galleryItem`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Gallery-item)|`field {` <br>`name: "galleryItem",`<br>`body: "https://waivio.nyc3.digitaloceanspaces.com/1661327547_be82a1df-e17a-44d2-8f08-836c3a53e1f7",` <br>`locale: "en-US"`<br> `id: "3r6ezkqmi4n"`<br>`}`|`body` - image link<br> `id` - ?|
|_____|____|
|[`price`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Price)|`field {` <br>`name: "price",`<br>`body: "30-50",` <br>`locale: "en-US"`<br>`}`|`body` - text about price|
|[`workTime`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Hours) Hours|`field {` <br>`name: "workTime",`<br>`body: "24/7",` <br>`locale: "en-US"`<br>`}`|`body` - text about hours|
|[`address`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Address)|`field {` <br>`name: "address",`<br>`body: "{\"address\":\"Address\", \"street\":\"Street\", \"city\":\"City\", \"state\":\"State\", \"postalCode\":\"Postal code\", \"country\":\"Country\"}",` <br>`locale: "en-US"`<br>`}`|`body` - include information from all fields: address, street, city, state, postalCode, country |
|[`map`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Map)|`field {` <br>`name: "map",`<br>`body: "{\"latitude\":\"52.464702\", \"longitude\":\"19.245764\"}"` <br>`locale: "en-US"`<br>`}`|`body` - include information from two fields: latitude, longitude |
|[`website`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Website)|`field {` <br>`name: "website",`<br>`body: "{\"title\":\"site\",\"link\":\"https://waiviodev.com/object/vvr-floret\"}"` <br>`locale: "en-US"`<br>`}`|`body` - include information from two fields: title, link |
|[`phone`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Phone)|`field {` <br>`name: "phone",`<br>`body: "test rest",` <br>`locale: "en-US"`<br>`number: "678876678",` <br>`}`|`body` - phone name `number` - phone number. Field type - string|
|[`email`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Email)|`field {` <br>`name: "email",`<br>`body: "test@test.com",` <br>`locale: "en-US"`<br>`}`|`body` - email information|
|[`link`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Social-links) Social links|`field {` <br>`name: "link",`<br>`body: "{\"linkFacebook\":\"jase-carmel\", \"linkTwitter\":\"jase-carmel\", \"linkYouTube\":\"jase-carmel\", \"linkInstagram\":\"jase-carmel\", \"linkGitHub\":\"jase-carmel\"}"` <br>`locale: "en-US"`<br>`}`|`body` - information form fields: linkFacebook, linkTwitter, linkYouTube, linkInstagram, linkGitHub |
|[`companyId`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Company-ID)|`field {` <br>`name: "companyId",`<br>`body: "{\"companyIdType\":\"TEST\", \"companyId\":\"35345T6456\"}",` <br>`locale: "en-US"`<br>`}`|`body` - information from fields: companyIdType, companyId <br>[details](https://github.com/Waiviogit/waivio/issues/3944)|
|`productId`|`field {` <br>`name: "productId",`<br>`body: "{\"productIdType\":\"TEST\", \"productId\":\"35345T6456\", \"productIdImage\": \"https://{link}\"}",` <br>`locale: "en-US"`<br>`}`|`body` - information from fields: productIdType, productId, productIdImage (optional) <br>[details](https://github.com/Waiviogit/waivio/issues/3943)|
|# **Block**| **SETTINGS**|
|`avatar`|`field {` <br>`name: "avatar",`<br>`body: "https://waivio.nyc3.digitaloceanspaces.com/1661327547_be82a1df-e17a-44d2-8f08-836c3a53e1f7",` <br>`locale: "en-US"`<br>`}`|`body` - image link|
|`title`|`field {` <br>`name: "title",`<br>`body: "test title",` <br>`locale: "en-US"`<br>`}`|`body` - object title|
|`background`|`field {` <br>`name: "background",`<br>`body: "https://waivio.nyc3.digitaloceanspaces.com/1661327547_be82a1df-e17a-44d2-8f08-836c3a53e1f7",` <br>`locale: "en-US"`<br>`}`|`body` - image link|
|`status`|`field {` <br>`name: "status",`<br>`body: "{\"title\":\"relisted\",\"link\":\"https://waiviodev.com/object/vvr-floret\"}",` <br>`locale: "en-US"`<br>`}`|`body` - status information, has 4 statuses: Unavailable, Relisted (+link), NSFW, Flagged |
|[`authority`](https://github.com/Waiviogit/waivio/wiki/Object-field:-Authority)|`field {` <br>`name: "authority",`<br>`body: "administrative",` <br>`locale: "en-US"`<br>`}`|`body` - has two options: administrative, ownership|