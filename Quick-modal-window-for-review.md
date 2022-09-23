Quick modal window for review located in https://dining.gifts/.
Quick dialog to submit dish photos in 3 steps - select a restaurant, dish / drink, add photos / text / tags, submit.

Click to open the modal:
1. home page dining.gifts -> "Submit dish photos" button;
2. map page dining.gifts -> "Submit dish photos" button or "Earn" button.

![image](https://user-images.githubusercontent.com/67378322/180392435-05c203ed-47fc-4cfa-a658-b40d353ccc2e.png)
![image](https://user-images.githubusercontent.com/67378322/180392545-977757a9-160b-42a7-953a-31ed5f01b38e.png)

|||
|----|---|
|`TITLE`|Submit dish photos and earn crypto!|
|`CROSS`|cross button to close the modal window|
|`STEPS`|3 steps to show for user where he is now: <ul><li>Find the dish</li><li>Submit photos</li><li>Confirm and earn</li></ul> <br>Depending on which step the user is on, the desired step is displayed in orange, the rest in gray.|

# 1 step
![image](https://user-images.githubusercontent.com/67378322/180393115-02422569-f56a-4174-b24a-2519719034b7.png)

In this step, user needs to choose a restaurant and dish or drink for review.
User can write a review on any restaurant (with campaign or without).
Restaurants with campaigns have "Earn" or "Earn up to".
"Select restaurant" is search field for restaurants.

![image](https://user-images.githubusercontent.com/67378322/180394973-6c6f2b3b-9227-43db-8983-5a19d648f9be.png)

"Select dish or drink" is disabled until the user selects a restaurant. It is search field for dish or drink for specific restaurants. 
User can write a review on any dish or drink (with campaign or without).
Dishes or drinks with campaigns have "Earn".
Only one campaign with the highest reward is displayed per dish / drink.

![image](https://user-images.githubusercontent.com/67378322/180396039-2c21fe07-a24d-44be-9d0f-5f4121e31e96.png)

After choosing restaurant / dish / drink, card is displayed.

"Next" button blocked until user chooses restaurant and dish / drink. After clicking, user goes to the 2nd step.

![image](https://user-images.githubusercontent.com/67378322/180397092-1d49c44a-0416-491d-a617-e5c1aea153d4.png)

# 2 Step
![image](https://user-images.githubusercontent.com/67378322/180398252-c92d6e14-0f59-4c22-aa60-34e0e0ce4082.png)

Requirement block - all requirements for post-review are located here.
- "Add minimum 1 original photos of {dish/drink}" - where {dish/drink} - link to secondary object (dish / drink).
Image block: 
- Area to choose photo - download or via link.
Text block "Did you like the presentation? The taste?" - not necessary to add text, can be empty.

Hashtags block: 
by default we add some hashtags - waivio, food, restaurant, {city}. {city} - from primary object (restaurant). In order to add a hashtag, you need to fully enter its name and press Enter.

Footer:
- "Previous" button - come back to step 1.
- "YOU EARN: C${price}" - show rewards for review.
- "Next" - go to step 3. If the requirements for the post are not met, then the button will be inactive.

![image](https://user-images.githubusercontent.com/67378322/180400231-c1bad513-de7e-40e5-ab9b-0a1aca87a796.png)

**Campaign booking takes place from the second to the third step.**

# 3 Step

![image](https://user-images.githubusercontent.com/67378322/180400685-0d88228f-046f-468c-986c-2e86e7ab25de.png)

Info:
This review meets all the technical requirements of the reservation and entitles you to specified rewards. The sponsor reserves the right to review all submissions manually before paying the rewards.
In many jurisdictions, readers should be informed that the review has been partially sponsored. In order to meet these requirements, the following notice will be added to your post:
This review was sponsored in part by @{sponsor}.

Where "the reservation" - link to reservation post, @{sponsor} - link to sponsor profile.

Footer:
- "Previous" button - come back to step 2, reservation will be canceled.
- "YOU EARN: C${price}" - show rewards for review.
- "Confirm" - publish the review.

Result:
![image](https://user-images.githubusercontent.com/67378322/180401877-41fb1d67-019d-4c9f-bfa2-06308f8b976e.png)


# Additional information and changes:
- if there is no reward for this dish, then the user should be warned about this  https://github.com/Waiviogit/waivio/issues/3967
![image](https://user-images.githubusercontent.com/67378322/191964142-312a8068-dd4d-4fa7-802d-77c46f691fba.png)








