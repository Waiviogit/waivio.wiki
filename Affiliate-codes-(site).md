**Affiliate codes** - this page allows users to enter their affiliate codes for the site. 

![image](https://github.com/Waiviogit/waivio/assets/67378322/9a7154ec-897b-444c-a59b-05f26778330b)


### Element description
**`TITLE`**: Affiliate codes for {site}

**`TEXT`**:
```
Enter your affiliate program codes from various platforms, including Amazon.com, Walmart.com, and others. These codes will be automatically integrated into the 'Buy Now' links across your website's product listings. This ensures you earn affiliate commissions from all sales initiated by your website visitors.

Take advantage of the geo-targeting feature by entering affiliate codes for location-specific shops, such as Amazon.ca, Amazon.co.uk, and more. These codes will direct traffic based on the geographical location of your website visitors, thereby maximizing your potential affiliate revenues.

For a seamless and uninterrupted user experience, we also recommend checking and confirming the Product IDs on your products.
```
 
**`FIND_TITLE`**: Find affiliate program

**`FIEND_FIELD`**: search field by affiliate programs object type.

**`CODES_TITLE`**: Affiliate codes:

**`CODES_LIST`**: list of affiliate programs that user added. Affiliate card include name, code and Delete button. If a user deletes an affiliate code and then re-adds the same code, our system will recognize this action. Instead of creating a new update, we will automatically validate and update the existing code, adding approve vote.


### Additional information
- [affiliate / codes] with the introduction of the affiliate program object new interface is required for entering codes by users [#5563](https://github.com/Waiviogit/waivio/issues/5563)
- [social.gifts / affiliate] if the user has not set a region code, then button links for this region should not be used, but should lead to the one where the code is specified (according to the country-region-global hierarchy) [#5612](https://github.com/Waiviogit/waivio/issues/5612)
- [affiliate / search] When you search for Amazon, not all of their affiliate programs show up in the search results. Apparently our list of results is limited in quantity. The number of results from such a search should be significantly increased. [#5990](https://github.com/Waiviogit/waivio/issues/5990)
- The site's affiliate code must be rejected if the user deletes the site. And then if the user adds the site again (exactly the same) and the code is the one that already existed, then you need to send approve. To make this code work again. [#5919](https://github.com/Waiviogit/waivio/issues/5919)
- Vote should be 1% for affiliate code update if it was added via Affiliate codes pages (user and sites) [#5988](https://github.com/Waiviogit/waivio/issues/5988)
- [social.gifts / profile] if the user has a store, but has not specified personal affiliate codes, then on social.gifts sites the affiliate codes of the site should be inserted there [#6740](https://github.com/Waiviogit/waivio/issues/6740)

