Parent page https://github.com/Waiviogit/waivio/wiki/%5BObject%5D-General-info-about-update-request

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


|Field Name|Example Value (in JSON)|Description|
|--|--|---|
|`parent`|`field {` <br>`name: "parent",`<br>`body: "nbj-test",` <br>`locale: "en-US"`<br>`}`|`body` - object permlink|
|# **Block**|# **Menu**|
|`listItem` (List)|`field {` <br>`alias: "test list"` <br> `type: "menuList"` <br>`name: "listItem",`<br>`body: "nbj-test",` <br>`locale: "en-US"`<br>`}`|`alias` - list title. Field type: string<br>`body` - object permlink <br> `type` - listItem has 2 types: menuList, menuPage. For list should be "menuList" type|
|`listItem` (Page)|`field {` <br>`alias: "test page"` <br> `type: "menuPage"` <br>`name: "listItem",`<br>`body: "dfr-test-page-id17080903",` <br>`locale: "en-US"`<br>`}`|`alias` - page title. Field type: string<br>`body` - object permlink <br> `type` - listItem has 2 types: menuList, menuPage. For page should be "menuPage" type|
|`button`|`field {` <br>`name: "button",`<br>`body: "{\"title\":\"Button\", \"link\":\"https://waiviodev.com/object/vvr-floret\"}",` <br>`locale: "en-US"`<br>`}`|`body` - include information about title and link|
|`newsFilter`|`field {` <br>`name: "newsFilter",`<br>`body: "{\"allowList\":[[\"lqd-test-rest-id04071600\", \"yht-test-rest-id27071652\"], [\"nbj-test\"]], \"ignoreList\":[\"lac-closed-panda\"], \"typeList\":[\"restaurant\"]}",` <br>`locale: "en-US"`<br> `title: "News"` <br>`}`|`body` - include information about news filter rules: allowList, ignoreList, typeList. This field includes object permlinks |
|`blog`|`field {` <br>`name: "blog",`<br>`body: "daine-cherry",` <br>`locale: "en-US"`<br> `blogTitle: "Blog"` <br>`}`|`body` - username, `blogTitle` - title for blog|
|`form`|`field {` <br>`name: "form",`<br>`body: "{\"formTitle\":\"Google form\", \"formColumn\":\"Middle\", \"formForm\":\"Link\", \"formLink\":\"https://u014064.stepform.io/034U7gF\"}",` <br>`locale: "en-US"`<br> `title: "Google form"` <br> `column: "Middle"` <br> `form: "Link"` <br> `link: "https://u014064.stepform.io/034U7gF"` <br>`}`|`body` - all info<br> `blogTitle` - title for blog <br>`column` - has 3 options: "Middle", "Middle + Right", "Entire Width" <br> `form` - has 2 option: "Link", "Widget" <br>`link` - link value or widget code |

