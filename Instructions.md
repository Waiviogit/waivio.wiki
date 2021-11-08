To get started, the user must agree to the legal working conditions.

|`TITLE`|"Referral instructions:"|
|----|----|
|`DESCRIPTION`|"To reveal the instructions and to participate in the Referral program you must agree to the terms on conditions of the service."|
|`CHECKBOX`|"*I have read and agree to the Terms and Conditions of the service. I also acknowledge that I am not operating any online or offline service in violation of the laws of British Columbia, Canada.". Where "Terms and Conditions" - link https://waivio.com/object/xrj-terms-and-conditions/page|
||after activating the checkbox, instructions are loaded|
|`EXPLANATIONS`|**Direct links:**<br>Simply add ?ref={userName} to any Waivio page URL<br>For example:<br>https://www.waivio.com?ref={userName}<br>https://www.waivio.com/rewards/all?ref={userName} <br> {userName} - the name of the currently logged-in user|
||`WIDGET` |
|`TITLE`|"Waivio widget:"|
|`DESCRIPTION`|"This page-size widget is designed to show relevant active rewards. Paste the following code into your webpage:"|
|`CODE`|`<iframe src="https://waivio.com/rewards/all/?display=widget&userName=someUserName&ref=mnb89" height="400" width="350" style="border: none;">Can't load Rewards widget.</iframe>`|
|`COPY`|button to copy the widget code (`CODE`)|
|`EXAMPLE`|See an example. Where "an example" - link https://waivio.com/rewards/all?display=widget|
|`NOTE`|"Please note that any misleading promotions are not allowed in accordance with the Referral agreement. Waivio reserves the right to terminate the referral program at any time for any reason."|


* If the user tries to remove the checkbox, then he needs to show the Terminate Referral program message and ask him to confirm the choice. In this case, the program stops and all new charges are not made (calculations that have already been made are saved). The binding of users at this moment must also be reset. If the user resumes participation in the program, he will start from scratch (except for previously processed charges).
* Widget - A customized code is provided here so that the Rewards page can be integrated into any site. At the start, we'll just show a combination of the middle and right columns that adjust to size, right down to the mobile view. Inside the widget, parameters are needed, such as the GPS region, which will be focused on in the widget. Other filters should also get there, which we will add to the standard rewards view (by sponsors, by types of rewards, by types of objects, by tags, etc.).

![2021-11-08_14-54](https://user-images.githubusercontent.com/67378322/140745603-2f18cfa9-8ec3-42b8-87a3-c6fed0e53a4a.png)

![2021-11-08_15-06](https://user-images.githubusercontent.com/67378322/140747171-48d348a6-9881-4c5e-ba29-e65e7acfaf29.png)

If the user is included in the blacklist, then he will not be able to participate in the program and the section with instructions looks like this:
![2021-04-12_13-32](https://user-images.githubusercontent.com/67378322/114381216-8b083200-9b93-11eb-8a33-dd15aa599640.png)