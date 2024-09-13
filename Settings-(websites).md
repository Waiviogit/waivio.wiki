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


The settings page provides centralized control over settings that impact the entire website. It allows for adjustments of parameters such as language preferences, currency settings, and verification methods, offering the website owner full control over key operational aspects.

## Language Preferences
This section allows users to select the default language for the website interface. The default language is set to English, but users can choose from other available languages via a dropdown menu. Note that individual users can customize their language preferences through personal settings.
Title: "Default language:".
Dropdown: drop-down with languages supported by platform. By default - English.
Note: "Users can select another language for the interface in the user settings."

![image](https://github.com/user-attachments/assets/577bef29-5dc8-450f-9294-d48f965b8065)

## Currency Settings
The base currency of the site is set to USD by default, with other options available in a dropdown menu. A note clarifies that exchange rates are provided by third-party services and may not always be fully accurate.
Title: "Base currency:"
Dropdown: drop-down with currencies supported by platform. By default - USD.
Note: "Disclaimer: Exchange rates are provided by third parties and may not always be accurate."

![image](https://github.com/user-attachments/assets/b8e02513-cf7f-4d45-aaf3-002e39c67f29)

## Object Control by Users
This feature gives website administrators full control over how users interact with objects on the platform. A checkbox, disabled by default, restricts object edits to approved administrators only. When enabled, object updates made by non-admin users will not be applied unless an administrator approves them. The restriction applies specifically to objects claimed by one of the administrators.
Title: "Object editing by users:"
Checkbox: Checkbox (disabled by default), which gives the owner and admin group full control over all objects on the site. That is, only object updates that are approved by them will be used to form objects. This function will need to be limited to objects that have been claimed by one of the administrators.
Checkbox text: "Do not allow users to make changes to objects on the website. Only updates by approved administrators will be used."

![image](https://github.com/user-attachments/assets/0b97886e-ccac-4255-8873-501d3aefb1a6)

## Google Analytics Integration
This section allows the website owner to add a Google Analytics 4 measurement ID to monitor site performance. A placeholder field is provided for entering the ID, which should follow the format “G-XXXXXXX.”
Title: "Google Analytics 4 property ID:"
Input: Input for Google Analytic tag. Placeholder - "Paste Measurement ID here"
Note: "You can monitor website performance using Google Analytics. Please note, that Google Measurement ID should look like G-XXXXXXX."

![image](https://github.com/user-attachments/assets/61adeb8c-7602-4d38-8a3a-37a5387ad33e)

## Google Search Console Verification
To verify site ownership with Google Search Console, the website owner can input an HTML verification tag. A placeholder field allows for easy entry of the tag, which will be added to the website's header.
Title: "Google Search Console HTML verification tag:"
Input: input for HTML verification tag. Placeholder - "Paste your meta tag here"
Note: "Obtain an HTML verification tag from Google Search Console and enter it here to verify site ownership. This tag will be added to your site's header."

![image](https://github.com/user-attachments/assets/dde17017-db89-493d-87be-2c24d9cd5107)

## Google Ads Configuration
To enable outbound click tracking in Google Ads, this section provides fields for the outbound click config command and event snippet. The config command should follow the format gtag('config', 'AW-XXXXX'), and the event snippet can be used to track conversions. Instructions for obtaining these values are provided within the section.
Title: "Google Ads Outbound Click Config Command:"
Input: input for config command. Placeholder - "Paste your Config Command here (e.g., gtag('config', 'AW-XXXXX');)"
Note: "To find the 'config' command in Google Ads, navigate to Tools > Conversions > Outbound Click > Tag Setup > Install Tag Yourself > Google Tag > The Google tag is already installed on all pages..."
![image](https://github.com/user-attachments/assets/71175a00-e3d6-4267-9aa1-e1df2163ba0a)
Title: Google Ads Outbound Click Event Snippet:
Input: text field for code snippet code. Placeholder - "Paste your Event Snippet for Outbound Click here"
Note: To find the event snippet in Google Ads, navigate to Tools > Conversions > Outbound Click > Tag Setup > Install Tag Yourself > Event Snippet > Click.

![image](https://github.com/user-attachments/assets/575ca80f-1ed9-49b9-833a-d0ed9a793143)

## Beneficiary Settings
The website owner can designate a beneficiary to receive a percentage of rewards generated by posts submitted through the platform. By default, the beneficiary is set to the user account, but this can be changed to another user. The percentage of rewards given to the beneficiary is set at 5% by default, but this value can be adjusted as needed.
Title: Beneficiary
Note: The website owner may earn a share of the author rewards on posts submitted using their website.
Account: "Beneficiary account:" by default - user account. It is a field for searching a user, and adding him as beneficiary. On waivio - waivio - receives the beneficiary reward, but for the site, the user can change this setting.
Percent: "Beneficiary %:" percent for beneficiary. By default - 5%.

![image](https://github.com/user-attachments/assets/3c9cfb26-5494-4919-9c6f-007b143d6374)

## Referral Payments
Website owners have the option to receive referral commissions when users claim rewards through the platform. A field is provided for specifying the account that will receive referral payments. Referral commissions are governed by the terms set by the Campaign Management Services used by sponsors.
Title: Referral payments
Note:The website owner may receive referral commissions when users claim their rewards through the website.
Account: "Account for referral payments:" by default - user account. It is a field for searching a user, and adding him as referral. On waivio - waivio - receives the referral reward, but for the site, the user can change this setting.
Note 2:	The terms for referral commissions are defined by the Campaign Management Services used by sponsors to launch their campaigns.
Save: button "Save" to save the changes

![image](https://github.com/user-attachments/assets/b85f7657-c557-4139-ab42-c85825690445)

## Save Changes
At the bottom of the page, a "Save" button allows the website owner to apply any changes made to the settings.

![image](https://github.com/user-attachments/assets/3c75d319-7ca5-4e2c-ad50-d6b7615fea0e)
