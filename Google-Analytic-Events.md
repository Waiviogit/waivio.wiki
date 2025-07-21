* view_${objectType}
* publish_post
* reblog
* vote_comment
* publish_post
* publish_comment
* on_click_submit_dish_photos
* buy_now
* login_${socialNetwork}
* login_hive_singer
* click_button_find_rewards
* view_user_profile
* getObjectName(obj)
* search_${props.searchType.toLowerCase()}
* search_dish_in_quick_rewards_modal
* search_restaurant_in_quick_rewards_modal
* create_post_in_quick_rewards_modal
* reserve_proposition_in_quick_rewards_modal
* posted_review
* evenName - sing_in/sing_up?
* use_search (social sites)
* click_submit_photos (social sites -> product page -> Submit photos button)
* view_post (social sites)


______-
## 🔍 Google Analytics Events 

### 📄 Main Menu Navigation

**Track clicks on main menu items:**

* `click_myfeed`
* `click_earn`
* `click_mainshop`
* `click_tools`
* `click_about`

**Track page views when users open the pages:**

* `view_myfeed`
* `view_earn`
* `view_mainshop`
* `view_tools`
  *(Note: `view_about` not needed as it's an object page.)*

---

### 🔎 Search & Voting

* `use_search` — When the user uses the search functionality
* `add_vote` — When the user votes
* `search_${props.searchType.toLowerCase()}` — Dynamic search event
* `search_dish_in_quick_rewards_modal` — Search for dishes inside Quick Rewards modal
* `search_restaurant_in_quick_rewards_modal` — Search for restaurants inside Quick Rewards modal
* `vote_comment` - Vote for comment

---

### 🧭 Header Interactions

**Track clicks on header elements:**

* `click_logo` — When clicking the site logo
* `click_editor` — When clicking the editor button
* `click_profile` — When clicking the user profile

---

### 📝 Post Publishing

* `publish_post` — After clicking the “Publish” button in the preview
* `create_post_in_quick_rewards_modal` — User creates a post inside Quick Rewards modal
* `publish_comment` — User publishes a comment
* `posted_review` — User posts a review

---

### 🔐 Sign-In Flow

**Click events for sign-in UI:**

* `click_sign_in` — When the sign-in button in the header is clicked
* `click_sign_in_hivesigner` — Click on HiveSigner option
* `click_sign_in_hiveauth` — Click on HiveAuth option
* `click_sign_in_google` — Click on Google sign-in option

*(Note: There is an existing `sign_in` event, but its usage is unclear — consider removing it.)*

**Events confirming successful sign-in (for funnel analysis):**

* `signed_in_hivesigner`
* `signed_in_hiveauth`
* `signed_in_google`

These help differentiate between attempts and actual sign-ins.

---

### 🧱 Object Page Interactions

**Track clicks on interactive elements on object pages:**

* `click_follow_object`
* `click_edit_object`
* `click_heart`
* `click_write_a_new_review_for_object`


* `view_${objectType}` — Dynamic view event for object pages
* `view_post` — User views a post
* `view_user_profile` — User views another user’s profile
* `getObjectName(obj)` — Retrieves or logs object name (consider usefulness)
* `click_submit_photos` — From product page: “Submit photos” button
* `on_click_submit_dish_photos` — When submitting dish photos
* `buy_now` — User initiates a “Buy now” action
* `reblog` — User reblogs content
* `click_button_find_rewards` — Click on "Find Rewards" button
* `reserve_proposition_in_quick_rewards_modal` — Reserving a proposition in Quick Rewards modal
---

### 🚪 Logout

* `logout` — When the user logs out

### Additional information
* Add Google Analytics events [#7601](https://github.com/Waiviogit/waivio/issues/7601)