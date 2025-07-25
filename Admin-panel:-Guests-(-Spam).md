"Guests" Tab in Admin Panel.
The new "Guests" tab will include functionality to view information about guest users of Waivio.

# Users
The first tab under "Guests" is "Users".
It displays a list of all guest users, along with a search and mute feature.
- Search Field – Allows the admin to enter a search string and click the Search button. The user list below will be filtered based on the input. The search should work with or without the waivio_ prefix.
- Total number of guest users: {amount}
- User List – Displays all guest users by default, sorted in alphabetical order. Each user is shown in a card format, similar to the user search results in Discover, and includes a Mute button.

![Image](https://github.com/user-attachments/assets/4c151b4d-a727-408c-880a-4bab81899c7c)


_______________
# Spam

The guest spam system works by checking posts with AI using a degree-based scale to determine whether a post is spam before it is published. This does not apply to whitelisted guest users.

The second tab under "Guests" is "Spam".
It will display a list of guest users that were suspected in spam activities.
Each entry includes: 
- username;
- "Details" button that opens the Spam Details page;
- "Block" button to completely block the user (with an option to unblock them later, if needed).

![Image](https://github.com/user-attachments/assets/fa7cc1c6-f0b5-4233-8f10-8e8fbf7183d6)

## Block modal window
### Block
Text:
Block {user}
Are you sure you want to block this user? Their mana will be reset to zero with no possibility of recovery, but you can unblock them later if needed.

![Image](https://github.com/user-attachments/assets/0329d3af-e991-485a-bf12-c06f2246e05f)

### Unblock
Text:
Unblock {user}
Are you sure you want to unblock this user? Their mana will be fully restored.

![Image](https://github.com/user-attachments/assets/380e2ef1-0b58-4531-a0e9-46d7226fa7a1)

## Spam Details Page
After clicking "Details" in the Spam tab, the user will see a list of cases marked as spam, including:
- Date;
- Reason;
- Content with show more button;
- Back button.

![Image](https://github.com/user-attachments/assets/3c54f340-1dd4-4901-8e29-d453e61dbe1f)

## User Action if Blocked
If a user has been blocked by an admin, any attempt to perform an action should result in an error from the backend, which needs to be displayed.

### Additional information
- [#7538](https://github.com/Waiviogit/waivio/issues/7538)
- [#7556](https://github.com/Waiviogit/waivio/issues/7556)
- [spam / whitelist] Skip spam check for guest user posts if the user is on the whitelist when publishing the post. [#7689](https://github.com/Waiviogit/waivio/issues/7689)
- [admin / guest] Add guest users tab in Admin panel. [#7555](https://github.com/Waiviogit/waivio/issues/7555) [#7537](https://github.com/Waiviogit/waivio/issues/7537)
- [guest / spam] Improve the spam detection system for guests by adding a degree-based scale. [#7620](https://github.com/Waiviogit/waivio/issues/7620)
