As a social media platform, Waivio plays a crucial role in content sharing and interaction. 

**Posts** are a fundamental component of Waivio and its associated sites, providing users with a way to share, engage with, and discover content. The presentation of posts is designed to be consistent across the platform, ensuring a seamless user experience. Each post includes the following elements:
- **Author**: The name of the post's author.
- **Avatar**: The author's avatar image.
- **Expertise**: The author's expertise on Waivio.
- **Time**: The publication time of the post.
- **Platform**: The platform through which the post was published.
- **Objects**: Attached objects in the post. The last four objects are displayed.
- **Title**: The title of the post.
- **Image**: The post's image. The first image is displayed.
- **Text Preview**: A preview of the post's text.
- **Like**: A button to like the post. It defaults to gray and turns orange when clicked.
- **Like Counter**: Displays the number of likes. When hovered over, a tooltip shows the counter in orange. Votes less than 0.01 are not displayed. Clicking the counter opens a modal with details on who voted, their voting power in USD, and the percentage.
- **Comments**: A button to expand comments under the post.
- **Comments Counter**: Displays the number of comments.
- **Reblog**: A button to share the post on the user's own page.
- **Reblog Counter**: Shows the number of reblogs. Clicking it opens a modal with user details.
- **Actions**: Includes:
  - Follow {authorName}
  - Hide post: Hides the post for the user.
  - Mute {authorName}: Prevents the user from seeing posts and comments from the muted author.
  - Add to bookmarks
  - Flag post: Indicates dislike.
  - Share to Facebook
  - Share to X
  - Delete post: Allows deletion if the post has no likes or comments.
  - Reject rewards: Available for sponsors to reject rewards for a review.
  - Add {user} to blacklist: Allows sponsors to blacklist users.
- **Payout**: Displayed in orange with the Waivio icon when the post is eligible for Waiv rewards (has hashtags like waivio, waiv, palnet, neoxian, food). Hovering over the payout shows potential payout information in Hive, HBD, and Waiv. Clicking it opens a modal window. For posts older than 7 days, information about the author and curators is displayed.
![Post UI image](https://user-images.githubusercontent.com/67378322/145022501-e417125b-b0a0-4e59-98a6-0bd6958152f2.png)

There are three modes for viewing a post:
1. In feed.
2. Modal window: Accessed by clicking on the post in the feed.
3. Full-screen: Accessible by refreshing the page in modal window mode or clicking the full-screen button.

When publishing a review, include the message: "This review was sponsored in part by Waivio Service (@{sponsorName})" via Waivio.com and sites.  ![image](https://github.com/user-attachments/assets/c84f07a4-693f-471f-ad27-706e94683c82)


**Sorting**: In the tooltip and like modal window, sort from the largest upvote to the smallest.
![Image sorting example on like button](https://user-images.githubusercontent.com/67378322/169516611-f7e1d7b7-6a84-4761-891d-7e3f3b9f0502.png)
![Image sorting example on like modal window](https://user-images.githubusercontent.com/67378322/169516615-a60dd61e-3068-4692-b4b0-5815f3210a03.png)


**Map**: If a post contains a GPS marker, a map will be displayed. Users can add maps to their posts using platforms like [[worldmappin.com](https://worldmappin.com/)](https://worldmappin.com/) or [[peakd.com](https://peakd.com/)](https://peakd.com/) to generate a map code, which is then embedded in the post. Our system ensures that any maps included in posts are properly displayed at the end.


**Pin**: An authorized user can pin one post in their profile feed. The pinned post will always be displayed first.

### Post Additional Features:
- Post Visibility Control: Moderators and site owners can now hide posts on their sites, enhancing content management and moderation capabilities.
- Enhanced Tools for Sponsors: Sponsors viewing their sponsored posts now have access to additional tools: Reject Review and Add [user] to Blacklist. These features streamline the management of sponsored content, eliminating the need to search through reservations in the Earn / Reservations section.
- Linked Objects Display: Linked objects in posts are now separated into two distinct blocks, improving readability and organization.
- Direct Image Link Requests: If images from images.hive are unavailable, the system will now request image links directly, ensuring content continuity. 
- Image Borders: Borders have been added to images in descriptions of products, businesses, restaurants, lists, and posts, enhancing visual distinction and presentation.

### Additional information
- Add the ability to hide posts for the moderators, owners on their sites [#5011](https://github.com/Waiviogit/waivio/issues/5011)
- [posts / sponsors] when a sponsor looks at a sponsored post, he needs to be shown two additional tools: Reject review and Add [user] to blacklist - this is much more convenient than looking for reservations in Earn / Reservations [#5180](https://github.com/Waiviogit/waivio/issues/5180)
- [posts / share] It's time to change Twitter to X, and open the Share to X (and Share to Facebook) link in a new tab. This should work for both Waivio and *.Social.Gifts [#5787](https://github.com/Waiviogit/waivio/issues/5787)
- Separate linked objects list to 2 blocks in posts [#5716](https://github.com/Waiviogit/waivio/issues/5716)
- If images from images.hive are not available, we will request image links directly. [#6193](https://github.com/Waiviogit/waivio/issues/6193)
- [social.gifts / post] The internal link from the comment on Waivio works correctly, but the social.gifts site opens to a blank page. [#6260](https://github.com/Waiviogit/waivio/issues/6260)
- [social.gifts / posts] Post text and pictures are shown incorrectly. Waivio also has a bug. [#6318](https://github.com/Waiviogit/waivio/issues/6318)
- [images / border] Add borders to images in the descriptions of products, businesses, restaurants, lists and posts [#6899](https://github.com/Waiviogit/waivio/issues/6899)
- The default links we're adding to the editor does not have the original site host on external resources after clicking "Write Review" and publishing a post on sites and Waivio [#7010](https://github.com/Waiviogit/waivio/issues/7010)
- [social.gifts / comments] Links to objects in comments and posts on social.gifts should lead not to Waivio, but to this social.gifts site. Otherwise, owners lose interest in linking posts to objects. [#6945](https://github.com/Waiviogit/waivio/issues/6945)
- [post & comments / object links] Links to our objects should display the original publication site on external platforms (e.g., Peakd), while opening within the site context when accessed from our platforms. [#7009](https://github.com/Waiviogit/waivio/issues/7009)
- [post / table] Remove table black border in posts [#7071](https://github.com/Waiviogit/waivio/issues/7071)
- If there is a GPS marker, it would be beneficial to display a map as well. When writing posts, platforms like https://worldmappin.com/ or [peakd.com](https://peakd.com/) are used to place a marker on the map. A code is then generated and inserted into the post. We will ensure that all maps included in posts are displayed at the end. [#7054](https://github.com/Waiviogit/waivio/issues/7054)
- [social.gifts / page] images and horizontal videos to show without margins on the right/left on mobile. Basically, to maximize the presentation. [#7143](https://github.com/Waiviogit/waivio/issues/7143)
- [newsfeed / soundcloud] in newsfeed SoundCloud integration shows with an error, although in the post itself it looks correct [#7119](https://github.com/Waiviogit/waivio/issues/7119)
- [posts / links] if the post is written on social.gifts and it uses links to this social.gifts site, then when shown on Waivio many links open objects on the reviews pages instead of the content part. You should also check other types of objects. [#7157](https://github.com/Waiviogit/waivio/issues/7157)
- [telegram / errors] Send a notification to Telegram (Waivio Notifier) about posts that are not displaying correctly [#7066](https://github.com/Waiviogit/waivio/issues/7066)
- [social.gifts / YT shorts] show YouTube Shorts on tax with vertical TikTok videos. In profiles and other places too. [#7086](https://github.com/Waiviogit/waivio/issues/7086)
- [social.gifts / base obj] if a site contains a link to the base object of this site, then the transition should be to the first page of the site [#7369](https://github.com/Waiviogit/waivio/issues/7369)Add Recommended Posts block to post SSR.
#7625

- [guest / post] Rewrite the guest's additional text using Markdown to ensure consistent display across all Hive platforms. [#7352](https://github.com/Waiviogit/waivio/issues/7352)
- Center text in Delete post modal window [#7389](https://github.com/Waiviogit/waivio/issues/7389)
- [image / slideshow] Add the ability to assign images to different objects and albums. Unify the slideshow for post and object images into a single view. [#7416](https://github.com/Waiviogit/waivio/issues/7416)
- Add Recommended Posts block to post SSR. [#7625](https://github.com/Waiviogit/waivio/issues/7625)
- [post / notice] if there are no Affiliate Links on objects in the post, then notice should not be shown. In this place, the text notice should be clarified (where it should appear). Text: This post contains affiliate links. Commissions may be earned from purchases made through these links at no extra cost to the buyer. [#7557](https://github.com/Waiviogit/waivio/issues/7557)
- [global / mute] Do not show posts and comments from globally muted users, when accessing their links directly. [#7657](https://github.com/Waiviogit/waivio/issues/7657)
- [posts / compliance] in posts where there are product cards with Buy buttons, add disclosure notice: "Affiliate Link", and at the end of the block: "Earns commissions on purchases" (if there were cards with Buy buttons). [#7541](https://github.com/Waiviogit/waivio/issues/7541)
- [ChatGPT / Waivio] when ChatGPT sends people to Waivio it replaces the @ symbol with %40 and this causes an error on Waivio [#7814](https://github.com/Waiviogit/waivio/issues/7814)
- [posts / pin] Add a pin option in the user profile’s Posts tab to allow posts to appear at the top as important (e.g., giveaway campaign posts, etc.) [#6919](https://github.com/Waiviogit/waivio/issues/6919)
- [social.gifts / recipe] a specific URL is causing an error [#7807](https://github.com/Waiviogit/waivio/issues/7807)
- Fix image display issues: Images may be misaligned in posts on the mobile version. Tables with images may also be misaligned on mobile. In some posts, images and GIFs are shown as links instead of displaying correctly. If images from images.hive are unavailable, the system should request direct image links to maintain content continuity (logic restored). [link](https://github.com/Waiviogit/waivio/issues/6193)
- [post / error] The post is displayed in a popup window, but causes an error when the page is reloaded. [#7991](https://github.com/Waiviogit/waivio/issues/7991)
- [posts / URLs] Some links in posts and comments are not highlighted as links. [#6755](https://github.com/Waiviogit/waivio/issues/6755)
- [posts / Odyssey] Check Odyssey video integration in posts [#7993](https://github.com/Waiviogit/waivio/issues/7993)
- [post / images] In this particular case, the images from the post are displayed normally in the feed, but when the post is opened, they are broken. [#7980](https://github.com/Waiviogit/waivio/issues/7980)
- Fix image spacing in posts on mobile [#7841](https://github.com/Waiviogit/waivio/issues/7841)
- Images from the post are not added to the related album of objects that was connected to the post via comments [#7415](https://github.com/Waiviogit/waivio/issues/7415)
- [posts / day 7] there are a couple of problems with day 7, when the calculation of rewards is done. [#7136](https://github.com/Waiviogit/waivio/issues/7136)
- [gallery / related] If a post is linked to an object with a comment, then the photos from the post should also end up in the Related album, so that later it would be easy to transfer them to Photos or other albums. [#7127](https://github.com/Waiviogit/waivio/issues/7127)
- [table / view] The column width in the table should adjust based on the content, not be fixed, in preview and posts. [#7470](https://github.com/Waiviogit/waivio/issues/7470)
- [rewards / posts] Sponsored rewards are not shown on posts. [#7524](https://github.com/Waiviogit/waivio/issues/7524)
- [social.gifts / post] on a particular post the reward is shown as $0.02, although in reality it is much higher. Psot was made 7 days ago. Maybe this is some period in the final calculation when such a discrepancy arises. [#6558](https://github.com/Waiviogit/waivio/issues/6558)
- [comments / rewards] In the earnings history, there is a record of a reward being accrued for a comment, but when I click on it, it shows $0 and there is not even a list of votes. [#8105](https://github.com/Waiviogit/waivio/issues/8105)