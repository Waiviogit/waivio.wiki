Main modal windows details [Add update object modal window. Main template](https://github.com/Waiviogit/waivio/wiki/Add-update-object-modal-window.-Main-template)

**News filter** - field to add filter to post feed for object.

|||
|--|--|
|`TITLE`|field for news filter title. Require field. Placeholder: News title|
|`TAGS`| search field for tags or objects, that must be in posts for the feed. One rule means that post should have all specific objects. After adding one object, user will see "Add new rule".  <br>label: FilterRule 1, FilterRule 2 etc.|
|`NEW_RULE`| link "Add new rule", to add new rule. That means that posts should have all objects that were added to one of the rules.|
|`LINK`|text field to enter link<br>Placeholder: Website|
|`CARD`|object avatar and name, and delete button, display above the search field, after the object was added.|
|`IGNORE`| user can add objects that will be ignored, so posts with these objects won't show in feed. Label: Ignore list. Ignore list has only "rules and"|
|`TYPES`| user can add object type, so posts, where this object type is present, will show. Label: List types. List types has only "rules and" |

All the tags that we add within one rule mean that all these objects must be on the post. (rules and)

Creating rules means that one of the rules must apply to the post. (rule or)
![image](https://user-images.githubusercontent.com/67378322/197472268-084e1298-2d86-4c36-bc10-f9e4e4e51f59.png)

![image](https://user-images.githubusercontent.com/67378322/197475890-521438cc-cef0-4162-a5d1-2ff8db812b4f.png)




### View mode in left sidebar:
- look like button;
- position: after button (type);
- if the object has added a newsFilter, we will open this post feed instead of Review tab, when user opens the object.

![image](https://user-images.githubusercontent.com/67378322/197152397-0c435b06-bcf2-47db-8061-a7204a9e8967.png)

### Action:
After clicking on Button in left sidebar, link will open in new tab.

![image](https://user-images.githubusercontent.com/67378322/197472184-235f39fc-b568-4b83-879b-87f0ceb217b0.png)





