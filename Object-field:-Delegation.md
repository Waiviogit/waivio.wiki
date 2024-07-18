Main modal windows details [Add update object modal window. Main template](https://github.com/Waiviogit/waivio/wiki/Add-update-object-modal-window.-Main-template)

**Delegation** - is a field designed to facilitate the delegation of exclusive administrative rights. Users can find and select a specific user to assign them administrative privileges limited to the site(s) where the assigning user holds ownership or administrator status. This ensures that the designated user gains administrative authority solely within the context of these specific site(s), without impacting broader site permissions. Place it in the Settings block, as the last item. The field for all object types.

![image](https://github.com/user-attachments/assets/93f28c43-e454-4b00-8db2-9e9e7fdc5d6b)

## Modal Window
Elements description:

`LABEL`: "User" field label.

`SEARCH`: search by users.

`NOTE`: "Assign a user to delegate exclusive administrative rights limited to the site(s) where you hold ownership or administrator status."

![image](https://github.com/user-attachments/assets/7abbc719-79f0-41de-9eca-47a743aa35d6)

## Usage
The site owner added a user using this field for an object. On the owner's site, the user can edit the object.

## Post-update
Template: {user} added delegation ({language}): {user}

Example: @wiv01 added delegation (English): new-way

![image](https://github.com/user-attachments/assets/a306273b-9234-4758-80b9-1a290e9dc69b)


## Additional information
- [object / delegation] add a new update-field: Delegation [#6565](https://github.com/Waiviogit/waivio/issues/6565)
