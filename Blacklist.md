To combat spam and fraud, campaign sponsors need a tool to manage blacklists:

<ol><li>Blacklist - a list of users who will not be able to take part in this sponsor's campaigns.</li>

<li>References - links to blacklists of other sponsors (taking into account one more level of nesting so that you can have blacklist aggregators).</li>

<li>Whitelist is a list of users who can participate in campaigns, even if they are included in other blacklists.</li></ol>

At the top of the page there is a navbar with three tabs.

# Blacklist
||User search block|
|-----|---|
|`TITLE`|"Add user to the blacklist"|
|`FIELD`|user search field. Placeholder - "Find users"|
|`DESCRIPTION`|"Blacklisted users cannot participate in any campaign sponsored by {userName}". {userName} - clickable, after clicking the user page opens|
|`USER CARD`|after clicking on the username when searching through the `FIELD`, the user card is displayed. The card has: <ul><li> waivio name - username on waivio, unique name</li><li>avatar</li><li>delete button - button to delete a user, cancel adding a user to the list</li></ul>|
|`ADD`|button to add a user to the list|


|List|after clicking on the button to add a user, the user card is displayed in this block |
|-----|---|
|`TITLE`|"Blacklist"|
|`EMPTY MESSAGE`|if the list is empty, the message "Your list is empty" is displayed|
|`USER CARD`| The card has: <ul><li> waivio name - username on waivio, unique name</li><li>avatar</li><li>expertise - user expertise on the site</li><li>delete button - button to remove a user from the blacklist</li></ul>|


![2021-11-08_11-43](https://user-images.githubusercontent.com/67378322/140719564-effb99e4-e0be-4dcb-91f2-04f3a8e6c96b.png)

# References
||User search block|
|-----|---|
|`TITLE`|"Recognize other users' blacklists"|
|`FIELD`|user search field. Placeholder - "Find users"|
|`DESCRIPTION`|"When you reference another user's blacklist, you also recognize all other blacklists referred to by that user"|
|`USER CARD`|after clicking on the username when searching through the `FIELD`, the user card is displayed. The card has: <ul><li> waivio name - username on waivio, unique name</li><li>avatar</li><li>delete button - button to delete a user, cancel adding a user to the list</li></ul>|
|`SUBSCRIBE`|button to add a user to the list|


|List|after clicking on the button to add a user, the user card is displayed in this block |
|-----|---|
|`TITLE`|"References"|
|`EMPTY MESSAGE`|if the list is empty, the message "Your list is empty" is displayed|
|`USER CARD`| The card has: <ul><li> waivio name - username on waivio, unique name</li><li>avatar</li><li>expertise - user expertise on the site</li><li>delete button - button to remove a user from the blacklist</li></ul>|

![2021-11-08_11-43_1](https://user-images.githubusercontent.com/67378322/140719566-4fcc49af-a040-4534-8311-ec888fbca1fb.png)


# Whitelist
||User search block|
|-----|---|
|`TITLE`|"Add user to the whitelist"|
|`FIELD`|user search field. Placeholder - "Find users"|
|`DESCRIPTION`|Whitelisted users can participate in any campaign (subject to campaign eligibility criteria) sponsored by {userName}". {userName} - clickable, after clicking the user page opens|
|`USER CARD`|after clicking on the username when searching through the `FIELD`, the user card is displayed. The card has: <ul><li> waivio name - username on waivio, unique name</li><li>avatar</li><li>delete button - button to delete a user, cancel adding a user to the list</li></ul>|
|`ADD`|button to add a user to the list|


|List|after clicking on the button to add a user, the user card is displayed in this block |
|-----|---|
|`TITLE`|"Whitelist"|
|`EMPTY MESSAGE`|if the list is empty, the message "Your list is empty" is displayed|
|`USER CARD`| The card has: <ul><li> waivio name - username on waivio, unique name</li><li>avatar</li><li>expertise - user expertise on the site</li><li>delete button - button to remove a user from the blacklist</li></ul>|

<br> * Several users can be added to the lists at once

![2021-11-08_11-44](https://user-images.githubusercontent.com/67378322/140719567-5a593fcd-6c78-4e3c-8288-64fd021f9f7b.png)

# Global blacklist
If user from this list muted users or hides posts, so there are will be hidden from all sites and waivio.

Users in global blacklist for testing purpose:
polt - staging
wiv01 - prod
