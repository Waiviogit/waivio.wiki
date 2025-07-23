The **Affiliate Codes** page allows users to enter their affiliate codes. By doing so, they can earn commissions from sales of products that are linked or mentioned in their profile, shop, posts, and comments. The user's affiliate code is given priority when used on various sites.

![image](https://github.com/Waiviogit/waivio/assets/67378322/fca6ece3-af9f-4c93-8db2-67318220401c)


### Element description
**`TITLE`**: Affiliate codes for @{username}

**`TEXT`**:
```
Enter your affiliate program codes from various platforms, including Amazon.com, Walmart.com, and others. These codes will be automatically integrated into the 'Buy Now' links across your profile, posts and comments. This ensures you earn affiliate commissions from sales initiated by your readers and followers.

Take advantage of the geo-targeting feature by entering affiliate codes for location-specific shops, such as Amazon.ca, Amazon.co.uk, and more. These codes will direct users based on their geographical location, thereby maximizing your potential affiliate revenues.

For a seamless and uninterrupted user experience, we also recommend checking and confirming the Product IDs on the referenced products.
```
 
**`FIND_TITLE`**: Find affiliate program

**`FIEND_FIELD`**: search field by affiliate programs object type.

**`CODES_TITLE`**: Affiliate codes:

**`CODES_LIST`**: list of affiliate programs that the user added. Affiliate cards include name, code, and Delete button. If a user deletes an affiliate code and then re-adds the same code, our system will recognize this action. Instead of creating a new update, we will automatically validate and update the existing code, adding approved vote.

## Add Affiliate Code Modal Window
When a user finds an affiliate program, they must specify codes value. To do this, a modal window will open.
- **Title:** Affiliate Program: {name}
- **Code Field:** A field where the user can enter the affiliate code value for the 1st code.
- **Frequency of use:** Slider to specify the likelihood of use when there is more than one code.
- **Add:** A plus "Add new codes" button to add another code for the same affiliate program.
- **Context:** Explanation that in the user's shop, this code will be implemented for the specified affiliate program.
- **Submit/Cancel:**
  - **Submit:** Action button to add the code. Upon clicking "Submit," the update will be published and added to the affiliate program object.
  - **Cancel:** Action button to cancel the action.

![image](https://github.com/user-attachments/assets/dfe4b072-5f9c-43eb-92de-3a555a462a59)

### Additional information
- [affiliate / personal] unable to add PERSONAL code. This may be because this code has already been used by another user (The same code can be used by different users.) [#5778](https://github.com/Waiviogit/waivio/issues/5778)
- If the user has a personal affiliate code, but not for sites, then pull this personal code for sites too [#5679](https://github.com/Waiviogit/waivio/issues/5679)
- [social.gifts / affiliate codes] on the TOOLS / Personal page allow editing personal affiliate codes [#5770](https://github.com/Waiviogit/waivio/issues/5770)
- Main task [#5564](https://github.com/Waiviogit/waivio/issues/5564)
- [affiliate / post] if the user specified affiliate codes, then they should be used when displaying links to products from the user's post. Ideally, it's good that the codes are saved on the post page when you go to it from the post. [#5711](https://github.com/Waiviogit/waivio/issues/5711)
- [affiliate / search] When you search for Amazon, not all of their affiliate programs show up in the search results. Apparently our list of results is limited in quantity. The number of results from such a search should be significantly increased. [#5990](https://github.com/Waiviogit/waivio/issues/5990)
- The site's affiliate code must be rejected if the user deletes the site. And then if the user adds the site again (exactly the same) and the code is the one that already existed, then you need to send approve. To make this code work again. [#5919](https://github.com/Waiviogit/waivio/issues/5919)
- Vote should be 1% for affiliate code update if it was added via Affiliate codes pages (user and sites) [#5988](https://github.com/Waiviogit/waivio/issues/5988)
- [social.gifts / profile] if the user has a store, but has not specified personal affiliate codes, then on social.gifts sites the affiliate codes of the site should be inserted there [#6740](https://github.com/Waiviogit/waivio/issues/6740)
- [affiliate / button] task 3919 (6975) for this program a 1:1.8 image was used to match the button size, but again white borders were formed. It would be better if the button was completely filled with the image. [#7013](https://github.com/Waiviogit/waivio/issues/7013)
- [site / affiliate] Add the ability to assign multiple affiliate codes to a single site for the same affiliate program [#6915](https://github.com/Waiviogit/waivio/issues/6915)
- [affiliate button / size] Fix proportion button size for affiliate button on social site object pages.
[#7110](https://github.com/Waiviogit/waivio/issues/7110)
- [site / affiliate] The Affiliate button should always be present on object page: If the site or user lack an affiliate code, leave the affiliate code field empty and use a word (affiliateId) instead, and still display the button. [#7563](https://github.com/Waiviogit/waivio/issues/7563)
- [social.gifts / buy now] If affiliate codes are not specified, then the Buy Now button must be shown both on product pages (done) and in lists. [#7612](https://github.com/Waiviogit/waivio/issues/7612)