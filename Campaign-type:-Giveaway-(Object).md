**Campaign Type: Giveaway (Object)**
Not connected to Giveaway (Post)

A sponsor can create a giveaway campaign for an **object**, similar to mention campaigns. Users will write posts about the giveaway objects, receive comments indicating they have a chance to win, and after the giveaway duration ends, winners will be selected. Payment records for the campaign (as sponsorship obligations) will be generated.

The campaign can be created via the **Create** page.

### Key Differences:
* **Giveaway** option added to the **Campaign Type** dropdown.
* Updated the label for **Reward** to: "Reward (per winner, USD)".
* Added a field **"Number of winners"**, similar to the giveaway post campaign. The campaign budget should be calculated as: budget = reward × number of winners.
* Added a new field titled **"Giveaway duration (days)"** to specify the giveaway period in days.
Default value: 7 days
Minimum value: 1 day
General information about has this will work: Posts will be considered starting from the end date, going backward by the number of days specified. For example, if the end date is the 21st and the duration is 3 days, posts from the 18th to the 21st will be included in the campaign. For instance, if the end date is tomorrow and the duration is 30 days, all qualifying posts from the past 30 days (before the end date) will be included. This is the expected behavior.
* Added a new field titled **"Result declaration time"** to specify the exact end date and time of the giveaway, including a recurring option. 
This field is not linked to the "Giveaway duration" field.
Default value: 7 days from the current date.
The winner selection will occur at this time.
The section should include:
  * A calendar input to choose the end date and time (default: 7 days from now).
  * A time zone dropdown (default: user’s current time zone).
  * A recurring dropdown based on [rrule](https://jkbrzt.github.io/rrule/), with the following options:
    * Does not repeat (default)
    * Daily
    * Weekly on {currentDayOfWeek} (e.g., Weekly on Friday)
    * Monthly on the {ordinal} {dayOfWeek} (e.g., Monthly on the third Friday)
    * Annually on {currentDate} (e.g., Annually on July 18)

![image](https://github.com/user-attachments/assets/a6c103c1-6cd1-4923-837d-d0b8f86df7f7)

![image](https://github.com/user-attachments/assets/8a2d9b0a-32e6-497a-a7c5-bf11a7f40680)

![image](https://github.com/user-attachments/assets/d107f797-b997-462d-8002-5311e8ce6563)



### Additional information
- Add a new campaign type: Giveaway (Object) [#7660](https://github.com/Waiviogit/waivio/issues/7660) [#7661](https://github.com/Waiviogit/waivio/issues/7661) [#7662](https://github.com/Waiviogit/waivio/issues/7662)