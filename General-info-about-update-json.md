Request – append-object.

Example Value (in JSON). Front side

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
    "lastUpdated": 1659946674699,
    "wobjectName": "test rest id05071512",
    "votePower": 100
}
```

Example Value (in JSON). Back side
```
{
    "author": "dw38h",
    "permlink": "wiv01-5bu8lnlxelw",
    "parentAuthor": "fgh87",
    "parentPermlink": "lqd-test-rest-id04071600",
    "transactionId": "fb9e5d5de0d797f56de1af10d45ecaa6c9b2fa6a"
}
```




|Field Name|Example Value (in JSON)|Description|
|--|--|---|
|`author`|`"author": "dw38h"`|Author of recently created comment with information about object field. <br>Field type: string.|
|`permlink`|`"permlink": "wiv01-5bu8lnlxelw"`|Unique name of recently created comment with append object. <br>Field type: string.|
|`parentAuthor`|`"parentAuthor": "fgh87"`|The name of the bot that created the object (author of comment with create object) to which the update is added. <br>Field type: string.|
|`parentPermlink`|`"parentPermlink": "lqd-test-rest-id04071600"`|Unique name of comment with create object which append related on. <br>Field type: string.|
|`transactionId`|`"transactionId": "fb9e5d5de0d797f56de1af10d45ecaa6c9b2fa6a"`|id of transaction with comment which include append object. <br>Field type: string.|










