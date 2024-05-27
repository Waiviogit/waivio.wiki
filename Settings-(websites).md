The Settings page is a centralized location for site-wide configurations. This page allows for the adjustment of various parameters such as language preferences, reward settings, and site verification methods. It is designed to offer the website owner control over the fundamental aspects of the website's operation.


|ELEMENT|DETAILS|
|--|--|
||**Language**|
|`TITLE`|Default language:|
|`DROP_DOWN`|drop-down with languages supported by platform. By default - English|
|`NOTE`|Users can select another language for the interface in the user settings.|
||**Currency**|
|`TITLE`|Base currency:|
|`DROP_DOWN`|drop-down with currencies supported by platform. By default - USD. [(Base currency details)](https://github.com/Waiviogit/waivio/wiki/Currencies)|
|`NOTE`|Disclaimer: Exchange rates are provided by third parties and may not always be accurate.|
||**Object view**|
|`TITLE`|Object editing by users:|
|`CHECKBOX`|checkbox (disabled by default), which gives the owner and admin group full control over all objects on the site. That is, only object updates that are approved by them will be used to form objects. This function will need to be limited to objects that have been claimed by one of the administrators.|
|`CHECKBOX_TEXT`|Do not allow users to make changes to objects on the website. Only updates by approved administrators will be used.|
||**Tag**|
|`TITLE`|Google Analytics 4 property ID:|
|`INPUT`|input for Google Analytic tag. Placeholder - "Paste Measurement ID here"|
|`NOTE`|You can monitor website performance using Google Analytics. Please note, that Google Measurement ID should look like G-XXXXXXX.|
||**HTML tag**|
|`TITLE`|Google Search Console HTML verification tag:|
|`INPUT`|input for HTML verification tag. Placeholder - "Paste your meta tag here"|
|`NOTE`|Obtain an HTML verification tag from Google Search Console and enter it here to verify site ownership. This tag will be added to your site's header.|
||**Outbound config**|
|`TITLE`|Google Ads Outbound Click Config Command:|
|`INPUT`|input for config command. Placeholder - "Paste your Config Command here (e.g., gtag('config', 'AW-XXXXX');)"|
|`NOTE`|To find the 'config' command in Google Ads, navigate to Tools > Conversions > Outbound Click > Tag Setup > Install Tag Yourself > Google Tag > The Google tag is already installed on all pages...|
||**Ads snippet**|
|`TITLE`|Google Ads Outbound Click Event Snippet:|
|`INPUT`|text field for code snippet code. Placeholder - "Paste your Event Snippet for Outbound Click here"|
|`NOTE`|To find the event snippet in Google Ads, navigate to Tools > Conversions > Outbound Click > Tag Setup > Install Tag Yourself > Event Snippet > Click.|
||**Beneficiary**|
|`TITLE`|Beneficiary|
|`NOTE`|The website owner may earn a share of the author rewards on posts submitted using their website.|
|`ACCOUNT`|"Beneficiary account:" by default - user account. It is a field for searching a user, and adding him as beneficiary. On waivio - waivio - receives the beneficiary reward, but for the site, the user can change this setting.|
|`PERCENT`|"Beneficiary %:" percent for beneficiary. By default - 5%|
||**Referral**|
|`TITLE`|Referral payments|
|`NOTE`|The website owner may receive referral commissions when users claim their rewards through the website.|
|`ACCOUNT`|"Account for referral payments:" by default - user account. It is a field for searching a user, and adding him as referral. On waivio - waivio - receives the referral reward, but for the site, the user can change this setting.|
|`NOTE_2`|The terms for referral commissions are defined by the Campaign Management Services used by sponsors to launch their campaigns.|
|`SAVE`|button "Save" to save the changes|

![image](https://github.com/Waiviogit/waivio/assets/67378322/3067be26-33dc-4dd6-9f62-68e0f4b8aa24)


### Additional information
- allow website owners to restrict object edits by users [#5734](https://github.com/Waiviogit/waivio/issues/5734)
- [site settings / GSC] Add HTML verification tag for social site to site Settings [#5944](https://github.com/Waiviogit/waivio/issues/5944)
- After saving the settings, if the GSC tag, Google Analytics tag, or Ads 2 fields have been changed, the cache will be reset.[#6658](https://github.com/Waiviogit/waivio/issues/6658)
- [social.gifts / outbound click] Outbound Click tracking in Google Ads requires integration of both Google Tag and Event Snippet. You need to add a field to Settings for Google Tag and integrate it into the pages along with the Event Snippet [#6331](https://github.com/Waiviogit/waivio/issues/6331)
- [social.gifts / Event snippet] Google Ads has a special code for tracking outbound clicks s conversions [#6221](https://github.com/Waiviogit/waivio/issues/6221)



