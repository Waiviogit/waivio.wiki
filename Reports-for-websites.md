By default, the general billing history for all sites and payments is shown.

If the user restricts the selection to a specific site, then payments are not shown (since they refer to the total balance).

If the sample is limited to only a certain period of time, then all transactions are shown, including payments.

![image](https://user-images.githubusercontent.com/42100432/93005615-7d100700-f507-11ea-9875-665d0aafaccb.png)

------

> Reports for websites:
> 
> Select the website: <br>
> Select the period: <br>
> From:  To:
> 
> Generate report
> 



***
Page for displaying payments history for sites

|TITLE|Reports for websites:|
|---|--|
|`WEBSITE`| a field for choosing a site. <br>The parameter list shows a list of all sites created by the user. <br>And also there is an option "All". <br>The user can find the site by name. <br>By default - the page shows all sites for all time - the newest at the top.<br> "Select the website:" - require field, so with asterisk |
|`PERIOD`|fields to add date period - From and Till. "Select the period"|
|`GENERATE`|"Generate report" - button to generate report depends on website and date|

||TABLE|
|--|--|
|`DATE`|date action in format `15-Nov-2021` |
|`ACTION`|action with payments for sites: <ul>name.template reservation - means that site is inactive or pending, but for domain reservation, user needs to pay 0.2 per day;<li></li>name.template hosting fee - means that site is active, and user needs to pay for using the site;<li></li><li>Payment to waivio.web - payment that user pays for sites.</li></ul>|
|`DAU`|average number of users for the previous day|
|`AMOUNT`|the number of payments or accrual for the use of sites|
|`BALANCE`|balance connected with website|


![2021-11-15_16-52](https://user-images.githubusercontent.com/67378322/141802777-c443f136-c825-4443-b7d0-ccc81d2e001f.png)

![2021-11-15_16-53](https://user-images.githubusercontent.com/67378322/141802779-588e0f1f-3e6e-4ff0-983d-ec2a65fa9573.png)

### Additional information
- [Hosting / Reports] This report on hosting costs in Canadian dollars is based on a fixed USD/CAD conversion rate for the entire report. Rate should be taken for every day. [#6242](https://github.com/Waiviogit/waivio/issues/6242)