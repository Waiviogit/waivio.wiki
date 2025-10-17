## Judges tab
A tab for judges to easily find the campaigns where they have been assigned as judges for contest campaigns and view all eligible posts.
This flow includes 3 steps: selecting a primary campaign → selecting a secondary object → viewing posts. Follows the usual Global/Local flow.
Place: Rewards block, after History.

## 1 step
The first screen displays a list of all primary campaigns where the user has been added as a judge.
It uses the standard primary campaign card layout.

Text displayed:
Judges
You have been selected as a judge for these campaigns.
And filter by sponsor.

<img width="4880" height="4072" alt="Image" src="https://github.com/user-attachments/assets/2448255e-013c-455d-b182-9172a1f1a4e2" />

## 2 step
The second screen shows a list of all secondary objects for the selected campaign.
Changes in this view:
- Instead of the "Submit" button, there will be a "See posts" button, which leads to Step 3.
- Breadcrumbs: Judges > {PrimaryObject}
- Filter by sponsor.

<img width="4880" height="4072" alt="Image" src="https://github.com/user-attachments/assets/4a1ae53e-1d63-4856-aa73-5f911beb3f37" />

## 3 step
- After clicking "See posts", the user will see all eligible posts displayed in feed format.
- At the beginning of the feed, there is a "View all" link that opens a modal window displaying all post links.
- Breadcrumbs: Judges > {PrimaryObject} > Posts

<img width="4880" height="4072" alt="Image" src="https://github.com/user-attachments/assets/5ad64fc8-fcea-47ec-89b1-7c7b1327c187" />

View all modal windows with post links in format name/post-permlink.
<img width="659" height="191" alt="Image" src="https://github.com/user-attachments/assets/e9d04b96-cd21-4698-89c1-88ec939fef24" />


## Judge notification
A notification in the bell and Telegram to inform the user that they have been added as a judge to a campaign. 
The notification URL should lead to the Judges tab, using a two-step navigation flow that displays the list of all related secondary objects.
The Telegram URL leads to main page Judge tab.

Bell text: You were added as a judge to {primaryObjectName}.

Telegram text: {username} was added as a judge to {primaryObjectName}.

<img width="956" height="695" alt="Image" src="https://github.com/user-attachments/assets/12ce9731-9818-46a1-a82b-058650b00c5d" />


### Additional information
- [judges / notification] Add a notification to the bell and Telegram to inform the user that they have been added as a judge to a campaign. [#7729](https://github.com/Waiviogit/waivio/issues/7729)
- [contest / judges] Add Judges tab to Rewards. [#7727](https://github.com/Waiviogit/waivio/issues/7727) [#7726](https://github.com/Waiviogit/waivio/issues/7726)