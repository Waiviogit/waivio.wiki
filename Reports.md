Page for creation of a report on people who completed the review. The report can be compiled for any hive user, who has ever been a sponsor (Guest user can't be a sponsor).
The page consists of a form for filling in with data to receive a report with exactly these criteria, and a table as a result. Reports displayed in WAIV token.

|`Page Title`|"Reports :"|
|---|---|

||`Form`|
|---|---|
|`Sponsor`| Title - "* Sponsor:". Sponsor search field. The required field is marked with an asterisk. Placeholder: "Find users". After searching for a sponsor and clicking on it in the search list, the card of the selected sponsor will be displayed below the field.|
|`Sponsor Card`| by default, the card of the user who is authorized is selected. <br>After searching for a sponsor (`SPONSOR`) and clicking on it in the search list, the card of the selected sponsor will be displayed below the field. <br>There is a cross button on the card to delete. <br>If you delete the card, the `SUBMIT` button will be inactive.|
|`From`|Title - "From:". Date selection field, from this date reports will be displayed. Placeholder - "Select date and time". After clicking, the calendar opens.|
|`Till`|Title - "Till:". Date selection field, reports will be displayed before this date. By default, the real time date is displayed. After clicking, the calendar opens.|
|`Total Amount`| Title - "Or total amount:". <ul><li>Field for entering the total amount of payments for the campaign. Placeholder - "Enter amount".</li><li>Dropdown for currency selection. Items: WAIV (by default), {userCurrency}.</li><li>Checkbox to enable processing fee "Include processing fees" - all additional transfers, commissions are taken into account.</li></ul>|
|`Object`|Title - "With links to an object:". A field for searching for an object by which objects will be displayed. Placeholder - "Find object". After searching for a sponsor and clicking on it in the search list, the card of the selected sponsor will be displayed below the field. Optional.|
|`Object Card`| by default, the card of the user who is authorized is selected. <br>After searching for an object (`OBJECT`) and clicking on it in the search list, the card of the selected object will be displayed below the field. <br>There is a cross button on the card to delete.|
|`Submit`|button "Submit" to confirm report generation. After clicking, a block is displayed with the entered information on which to generate a report.|
|`Hive Reports`|"Report (HIVE) link to HIVE reports."|

Information on which the report will be generated -  text block where information from the form is displayed. <br>Consists of:
<br>Reviews sponsored by @{sponsorName}
<br>From: {date}
<br>Till: {date}
<br>With links to an object: {objectName}
<br>Total amount: {amount}


||`Table`|
|---|---|
|`Date`|  the date of the transfer. Title - "Date & Time (GMT)".|
|`Action`| additional information about the written review:<ul><li>Review by @{user} (requested by @sponsor)</li><li>Review: {primaryObject}, {secondaryObject}</li><li>Beneficiaries: {mainApp} (3%), {sponsor} (97%)</li></ul> <br>All names (users and objects) are clickable, after clicking the corresponding page opens. In the second line of the review is also clickable, after clicking a full screen of the review of the post opens. All clickable links are highlighted in orange. <br>Title - "Action".|
|`Details`| links:<ul><li>Reservation - link to reservation</li><li>Report - link to report</li></ul>|
|`Amount`| the amount of remuneration for a specific review. The amount for the review, if a new one appears, then a new one is added to the old amount|
|`Balance`| running total |

![image](https://user-images.githubusercontent.com/67378322/224737410-3cb2b494-9375-4043-9fdf-f14183d598bf.png)


### Additional information
- [rewards / report] change "Power" to "Upvotes" since WAIV, unlike HIVE, is awarded for posts in liquid form. [#7286](https://github.com/Waiviogit/waivio/issues/7286)