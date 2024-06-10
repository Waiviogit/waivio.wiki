# What is object?
An object on Waivio is a user-created entity such as a restaurant, hashtag, business, product, etc.,  which is given a unique URL (permlink) on the Hive blockchain. It serves as a specific reference point that can be linked to posts and contributes to the structured accumulation of knowledge within the Waivio and Hive ecosystem.

# How it works?
Simplified concept: Object type это пост, каждый комментарий 1го уровня под ним это объект. Комменты 2го уровня и дальше это его апдейты. Пользователи через наших ботов добавляют апдейты, и голосуют за них, апдейты с голосом посильнее выигривают.


# Object types
Object types that you can be interested in: product, book, business, restaurant, list, page.
Каждый с этих типов имеет список полей, то есть информация которая может быть добавленна к каждому объекту.

## Product object type список полей которые может добавить пользователь

|Object type|Fields |
|---|---|
|product|status, avatar, authority, name, title, background, parent, tagCategory, categoryItem, galleryAlbum, galleryItem, listItem, button, newsFilter, sortCustom, rating, price, description, website, blog, form, productId, dimensions, productWeight, groupId, options, departments, merchant, manufacturer, brand, features, pin, remove, menuItem, related, addOn, similar, delegation, menuPage|
|business|status, avatar, authority, name, title, background, parent, tagCategory, categoryItem, galleryAlbum, galleryItem, listItem, button, newsFilter, sortCustom, rating, price, description, workTime, address, map, website, phone, email, link, blog, form, companyId, pin, remove, menuItem, walletAddress, delegation, menuPage|
|restaurant|status, avatar, authority, name, title, background, parent, tagCategory, categoryItem, galleryAlbum, galleryItem, listItem, button, newsFilter, sortCustom, rating, price, description, workTime, address, map, website, phone, email, link, blog, form, companyId, pin, remove, menuItem, walletAddress, delegation, menuPage| 
|list|status, avatar, authority, name, title, background, parent, tagCategory, categoryItem, galleryAlbum, galleryItem, website, description, listItem, sortCustom, pin, remove, delegation, menuPage|
|page|status, avatar, authority, name, title, background, parent, tagCategory, categoryItem, galleryAlbum, galleryItem, pageContent, website, description, pin, remove, delegation|

(убрать legacy поля?)
(перечисления, детали ко каждому полю ниже)



# Field detailed information
...


"permlink": "string", - рандомная стринга, по правилам генерации пермлинков (без специальных символов и т.д.)
"parentAuthor": "string", - автор объекта
"parentPermlink": "string", - author_permlink пермлинк объекта

body - кастомная запись


# Add field general payload
Request – /objects-bot/append-object

### Template:
```
{
    "author": "string",
    "permlink": "string",
    "parentAuthor": "string",
    "parentPermlink": "string",
    "body": "string",
    "title": "string",
    "field": {
        "name": "string",
        "body": "string",
        "locale": "string"
    }
}
```

### Details:

|Field Name|Example Value (in JSON)|Description|
|--|--|---|
|`author`|`"author": "wiv01"`|Author of comment. <br><br>Field type: string.|
|`parentAuthor`|`"parentAuthor": "fgh87"`|The name of the bot that created the object (author of comment with create object) to which the update will be added. <br><br>Field type: string.|
|`parentPermlink`|`"parentPermlink": "lqd-test-rest-id04071600"`| The unique permalink of the object where users want to add related updates. It's the specific object permlink to which the update field will be appended (From author_permlink field for object).  <br>Example: A user wants to add an updated field to "test1" object (https://example.com/test1). In this case, "parentPermlink" would be "test1".<br><br><br>Field type: string.|
|`body`|`"body": "@wiv01 added parent (English):\n vuf-test-rest-v6"`|Custom text with update information. <br>Template: @{username} added {field} ({locale}): {details}. <br>Example: @wiv01 added description (English):/n test <br><br>Field type: string.|
|`title`|`"title": ""`|Should be empty because for comments don't need to send title.<br><br>Field type: string.|
|`permlink`|`"permlink": "wiv01-5bu8lnlxelw"`|Random string, following the rules for generating permalinks (without special characters, etc.). <br><br>Field type: string.|
|`field`|`"field": {`<br>`"name": "parent",` <br>`"body": "vuf-test-rest-v6",` <br> `"locale": "en-US"` <br>`}`|Information about update. <br>Field type: object. <br> `name` - name of field. Field type: string; <br>`body` - value of field. Field type: string; <br>`locale` - locale of field using locale identifier (en-US etc.). <br><br>Field type: string.|








### Example:
```
{
    "author": "wiv01",
    "parentAuthor": "fgh87",
    "parentPermlink": "lqd-test-rest-id04071600",
    "body": "@wiv01 added parent (English):\n vuf-test-rest-v6",
    "title": "",
    "field": {
        "name": "parent",
        "body": "vuf-test-rest-v6",
        "locale": "en-US"
    },
    "permlink": "wiv01-5bu8lnlxelw",
}
```


***
