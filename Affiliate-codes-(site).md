The **Affiliate Codes** (website) page allows users to enter and manage their affiliate codes for the website. These codes enable users to earn commissions from affiliate programs such as Amazon, Walmart, and others by automatically integrating them into 'Buy Now' links across the site’s product listings.

![image](https://github.com/Waiviogit/waivio/assets/67378322/9a7154ec-897b-444c-a59b-05f26778330b)


### Element description
Title: Affiliate codes for {site}

Text:
```
Enter your affiliate program codes from various platforms, including Amazon.com, Walmart.com, and others. These codes will be automatically integrated into the 'Buy Now' links across your website's product listings. This ensures you earn affiliate commissions from all sales initiated by your website visitors.

Take advantage of the geo-targeting feature by entering affiliate codes for location-specific shops, such as Amazon.ca, Amazon.co.uk, and more. These codes will direct traffic based on the geographical location of your website visitors, thereby maximizing your potential affiliate revenues.

For a seamless and uninterrupted user experience, we also recommend checking and confirming the Product IDs on your products.
```
 
Find: "Find affiliate program"

Find field: search field by affiliate programs object type.

Codes title: "Affiliate codes:"

Codes list: list of affiliate programs that user added. Affiliate card include name, code and Delete button. If a user deletes an affiliate code and then re-adds the same code, our system will recognize this action. Instead of creating a new update, we will automatically validate and update the existing code, adding approve vote.

Here’s a more refined and clearer version of the features section:

**Affiliate Code Features:**
- If a user has not provided a region-specific affiliate code, the system will default to the next available code in the country-region-global hierarchy. Button links for the missing region will redirect to the code that is set.
- If a user deletes a site, the corresponding affiliate code will be invalidated. However, if the user re-adds the same site with the same affiliate code, the system will automatically approve the code to make it active again.
- When an affiliate code is updated via the **Affiliate Codes** page (for both users and sites), it will automatically receive a 1% approval vote.
- If a user owns a store but hasn’t provided personal affiliate codes, the system will insert the website’s default affiliate codes on the **social.gifts** sites.


### Additional information
- [affiliate / codes] with the introduction of the affiliate program object new interface is required for entering codes by users [#5563](https://github.com/Waiviogit/waivio/issues/5563)
- [social.gifts / affiliate] if the user has not set a region code, then button links for this region should not be used, but should lead to the one where the code is specified (according to the country-region-global hierarchy) [#5612](https://github.com/Waiviogit/waivio/issues/5612)
- [affiliate / search] When you search for Amazon, not all of their affiliate programs show up in the search results. Apparently our list of results is limited in quantity. The number of results from such a search should be significantly increased. [#5990](https://github.com/Waiviogit/waivio/issues/5990)
- The site's affiliate code must be rejected if the user deletes the site. And then if the user adds the site again (exactly the same) and the code is the one that already existed, then you need to send approve. To make this code work again. [#5919](https://github.com/Waiviogit/waivio/issues/5919)
- Vote should be 1% for affiliate code update if it was added via Affiliate codes pages (user and sites) [#5988](https://github.com/Waiviogit/waivio/issues/5988)
- [social.gifts / profile] if the user has a store, but has not specified personal affiliate codes, then on social.gifts sites the affiliate codes of the site should be inserted there [#6740](https://github.com/Waiviogit/waivio/issues/6740)
- [affiliate / button] task 3919 (6975) for this program a 1:1.8 image was used to match the button size, but again white borders were formed. It would be better if the button was completely filled with the image. [#7013](https://github.com/Waiviogit/waivio/issues/7013)
- [affiliate button / size] Fix proportion button size for affiliate button on social site object pages.
[#7110](https://github.com/Waiviogit/waivio/issues/7110)
- [site / affiliate] The Affiliate button should always be present on object page: If the site or user lack an affiliate code, leave the affiliate code field empty and use a word (affiliateId) instead, and still display the button. [#7563](https://github.com/Waiviogit/waivio/issues/7563)
- - [social.gifts / buy now] If affiliate codes are not specified, then the Buy Now button must be shown both on product pages (done) and in lists. [#7612](https://github.com/Waiviogit/waivio/issues/7612)