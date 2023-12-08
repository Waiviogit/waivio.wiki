The Settings section for all sites is the same and contains general parameters: Default language, Base currency, Google Analytics 4 property ID, Beneficiary and Referral payments. By default, you can set 5%, and the website owner is like Beneficiary.

-----

> Settings <br> 
>
> Default language:<br> 
> Users can select another language for the interface in the user settings.
>
> Object editing by users:<br> 
> Do not allow users to make changes to objects on the website. Only updates by approved administrators will be used.
>
> Base currency:<br> 
> Disclaimer: Exchange rates are provided by third parties and may not always be accurate.<br>
>
> Google Analytics 4 property ID:<br>
> Paste Measurement ID here<br>
> You can monitor website performance using Google Analytics. Please note, that Google Measurement ID should look like G-XXXXXXX.
> 
> Google Search Console HTML verification tag:<br>
> Paste your meta tag here<br>
> Obtain an HTML verification tag from Google Search Console and enter it here to verify site ownership. This tag will be added to your site's header.
> 
> Beneficiary
> The website owner may earn a share of the author rewards on posts submitted using their website.
> Beneficiary account:
> Beneficiary %:
>
> Referral payments
> The website owner may receive referral commissions when users claim their rewards through the website.
> Account for referral payments:
> The terms for referral commissions are defined by the Campaign Management Services used by sponsors to launch their campaigns.
> Save

* _About base currency_ https://github.com/Waiviogit/waivio/wiki/Currencies


***


|ELEMENT|DETAILS|
|--|--|
||**Language**|
|`TITLE`|Default language:|
|`DROP_DOWN`|drop-down with languages supported by platform. By default - English|
|`EXPLANATION`|Users can select another language for the interface in the user settings.|
||**Currency**|
|`TITLE`|Base currency:|
|`DROP_DOWN`|drop-down with currencies supported by platform. By default - USD|
|`EXPLANATION`|Disclaimer: Exchange rates are provided by third parties and may not always be accurate.|
||**Object view**|
|`TITLE`|Object editing by users:|
|`CHECKBOX`|checkbox (disabled by default), which gives the owner and admin group full control over all objects on the site. That is, only object updates that are approved by them will be used to form objects. This function will need to be limited to objects that have been claimed by one of the administrators.|
|`CHECKBOX_TEXT`|Do not allow users to make changes to objects on the website. Only updates by approved administrators will be used.|
||**Tag**|
|`TITLE`|Google Analytics 4 property ID:|
|`INPUT`|input for Google Analytic tag. Placeholder - "Paste Measurement ID here"|
|`EXPLANATION`|You can monitor website performance using Google Analytics. Please note, that Google Measurement ID should look like G-XXXXXXX.|
||**HTML tag**|
|`TITLE`|Google Search Console HTML verification tag:|
|`INPUT`|input for HTML verification tag. Placeholder - "Paste your meta tag here"|
|`EXPLANATION`|Obtain an HTML verification tag from Google Search Console and enter it here to verify site ownership. This tag will be added to your site's header.|
||**Beneficiary**|
|`TITLE`|Beneficiary|
|`EXPLANATION`|The website owner may earn a share of the author rewards on posts submitted using their website.|
|`ACCOUNT`|"Beneficiary account:" by default - user account. It is a field for searching a user, and adding him as beneficiary. On waivio - waivio - receives the beneficiary reward, but for the site, the user can change this setting.|
|`PERCENT`|"Beneficiary %:" percent for beneficiary. By default - 5%|
||**Referral**|
|`TITLE`|Referral payments|
|`EXPLANATION`|The website owner may receive referral commissions when users claim their rewards through the website.|
|`ACCOUNT`|"Account for referral payments:" by default - user account. It is a field for searching a user, and adding him as referral. On waivio - waivio - receives the referral reward, but for the site, the user can change this setting.|
|`EXPLANATION_2`|The terms for referral commissions are defined by the Campaign Management Services used by sponsors to launch their campaigns.|
|`SAVE`|button "Save" to save the changes|

![image](https://github.com/Waiviogit/waivio/assets/67378322/7fa997e5-a9de-4ec4-9ea0-8f5a4730d006)


### Additional information
- allow website owners to restrict object edits by users [#5734](https://github.com/Waiviogit/waivio/issues/5734)
- [site settings / GSC] Add HTML verification tag for social site to site Settings [#5944](https://github.com/Waiviogit/waivio/issues/5944)

