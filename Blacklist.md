To combat spam and fraud, campaign sponsors need a tool to manage blacklists:

<ol><li>Blacklist - a list of users who will not be able to take part in this sponsor's campaigns.</li>

<li>References - links to blacklists of other sponsors (taking into account one more level of nesting so that you can have blacklist aggregators).</li>

<li>Whitelist is a list of users who can participate in campaigns, even if they are included in other blacklists.</li></ol>

At the top of the page there is a navbar with three tabs.

# Blacklist
||User search block|
|-----|---|
|`Title`|"Add user to the blacklist"|
|`Field`|user search field. Placeholder - "Find users"|
|`Description`|"Blacklisted users cannot participate in any campaign sponsored by {userName}". {userName} - clickable, after clicking the user page opens|
|`User Card`|after clicking on the username when searching through the `FIELD`, the user card is displayed. The card has: <ul><li> waivio name - username on waivio, unique name</li><li>avatar</li><li>delete button - button to delete a user, cancel adding a user to the list</li></ul>|
|`Add`|button to add a user to the list|


|List|after clicking on the button to add a user, the user card is displayed in this block |
|-----|---|
|`Title`|"Blacklist"|
|`Empty Message`|if the list is empty, the message "Your list is empty" is displayed|
|`User Card`| The card has: <ul><li> waivio name - username on waivio, unique name</li><li>avatar</li><li>expertise - user expertise on the site</li><li>delete button - button to remove a user from the blacklist</li></ul>|

The list show not only those blocked by the user himself, but also those blocked by those whom this user trusts (References subscription).
References account name shows instead of button Delete.

![image](https://user-images.githubusercontent.com/67378322/224950515-96425bed-85e4-4aa1-90c0-92b71c1c0d7e.png)

# References
||User search block|
|-----|---|
|`Title`|"Recognize other users' blacklists"|
|`Field`|user search field. Placeholder - "Find users"|
|`Description`|"When you reference another user's blacklist, you also recognize all other blacklists referred to by that user"|
|`User Card`|after clicking on the username when searching through the `FIELD`, the user card is displayed. The card has: <ul><li> waivio name - username on waivio, unique name</li><li>avatar</li><li>delete button - button to delete a user, cancel adding a user to the list</li></ul>|
|`Subscribe`|button to add a user to the list|


|List|after clicking on the button to add a user, the user card is displayed in this block |
|-----|---|
|`Title`|"References"|
|`Empty Message`|if the list is empty, the message "Your list is empty" is displayed|
|`User Card`| The card has: <ul><li> waivio name - username on waivio, unique name</li><li>avatar</li><li>expertise - user expertise on the site</li><li>delete button - button to remove a user from the blacklist</li></ul>|

![image](https://user-images.githubusercontent.com/67378322/224950782-459e28d1-d365-4909-80fe-5b36e213e1dc.png)


# Whitelist
||User search block|
|-----|---|
|`Title`|"Add user to the whitelist"|
|`Field`|user search field. Placeholder - "Find users"|
|`Description`|Whitelisted users can participate in any campaign (subject to campaign eligibility criteria) sponsored by {userName}". {userName} - clickable, after clicking the user page opens|
|`User Card`|after clicking on the username when searching through the `FIELD`, the user card is displayed. The card has: <ul><li> waivio name - username on waivio, unique name</li><li>avatar</li><li>delete button - button to delete a user, cancel adding a user to the list</li></ul>|
|`Add`|button to add a user to the list|


|List|after clicking on the button to add a user, the user card is displayed in this block |
|-----|---|
|`Title`|"Whitelist"|
|`Empty Message`|if the list is empty, the message "Your list is empty" is displayed|
|`User Card`| The card has: <ul><li> waivio name - username on waivio, unique name</li><li>avatar</li><li>expertise - user expertise on the site</li><li>delete button - button to remove a user from the blacklist</li></ul>|

<br> * Several users can be added to the lists at once

![image](https://user-images.githubusercontent.com/67378322/224950841-08510b38-bf95-4ba0-82a2-1d8e3402a305.png)

# Global blacklist
If user from this list muted users or hides posts, so there are will be hidden from all sites and waivio.

Users in global blacklist for testing purpose:
polt - staging
wiv01 - prod
