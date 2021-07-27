You can make a report on all transactions in which the user participates. It is possible to generate reports for several users, exclude transactions from the total withdrawal of the amount.

![2021-07-21_17-16](https://user-images.githubusercontent.com/67378322/126504366-7611c22a-c45a-4f00-8503-b88bb85392c1.png)

> Advanced reports
> Accounts:
> Find users 
> If multiple accounts are included in the report, transactions between the specified accounts are excluded from the totals calculations for withdrawals and deposits.
>
> From:
> To:
> Select start date
> Select end date
>
> Base currency:
> Submit
>
> TOTAL: Deposits: -. Withdrawals: -. (Totals can be calculated only for a defined from-till period.)
> X) - Use this field to exclude an entry from the totals calculation.
>
> Disclaimer: The information provided by this site, including financial reports, is provided on an ""as is"" basis with no guarantees of completeness, accuracy, usefulness or timeliness. Waivio Technologies Inc. assumes no responsibility or liability for any errors or omissions in the content of this site.


At the first access to the report:
* the account of this user is selected, from the tab of the wallet of which the transition was made;
* date fields are empty;
* the base currency selected is the one selected on the waivio website;
* the table displays records from the newest;
* the table displays the last 10 records of the user and the show more button;
* by clicking on the show more button, 10 records are loaded;
* when you hover over the show button, the button is highlighted in orange, and the cursor pointer.


<p><b> To generate a report for specific dates and users, you need to fill in all the required fields:</b>

<ul>
<li>Accounts: - chose one or multiple accounts</li>
<li>From: - first date of report</li>
<li>Till: - last date of report</li>
<li>Base currency: - currency in which the report will be generated</li></ul>


***

<p>"Calendar" button - open calendar

![](https://i.imgur.com/GcawDE2.png)

<p>"Account creation" button - chose date when account was created 
In case of there are several accounts, the earliest date will be chosen
The calendar close after clicking on the button "Account creation"

![](https://i.imgur.com/soD5agX.png)

<p>"Today" button - chose today's date

![](https://i.imgur.com/r1leJTA.png)

 
"Submit" button - confirm action to generate a report.

***


"TOTAL" - describe total amount of withdraw and deposit.
<br>Default view: `TOTAL: Deposits: -. Withdrawals: -. (Totals can be calculated only for a defined from-till period.)`
<br>After click submit:
<br>1 state - when loading a report- `TOTAL: Deposits: {currencyPrefix}{number}. Withdrawals: {currencyPrefix}{number}. (Loading...)`
<br>2 state - report generation has ended - `TOTAL: Deposits: {currencyPrefix}{number}. Withdrawals: {currencyPrefix}{number}. (Completed)`


<p>1-Deposit sum
<p>2-Withdrawal sum
<p>"Summary string" view while the data is being loaded and the TOTALS are changing

![](https://i.imgur.com/STChlZB.png)

<p>"Summary string" view hen the data is finalized, report

![](https://i.imgur.com/zyHAWEc.png)

<table> 
<tr>
<th>Name of row</th>
<th>Description of row</th></tr>
</tr>
<tr>
<td>X</td>
<td>Exclude an entry from the totals calculation</td>
</tr>
<tr>
<td>Date</td>
<td>Date of transaction</td>
</tr>
<tr>
<td>HIVE</td>
<td>Amount of withdrawal/deposit hive</td>
</tr>
<tr>
<td>HP</td>
<td>Amount of hive power received after transaction</td>
</tr>
<tr>
<td>HBD</td>
<td>Amount of transferred hive dollars from account</td>
</tr>
<tr>
<td>HIVE/USD</td>
<td>Rate of HIVE to dollar at the time of transactions in the wallet</td>
</tr>
<tr>
<td>HBD/USD</td>
<td>Rate of HIVE dollar to dollar at the time of transactions in the wallet</td>
</tr>
<tr>
<td>+/-</td>
<td><p>Indicate deposit or withdrawal transactions. Above the table, show the grand total of Deposits / Withdrawals (total includes both HIVE and HBD)
<b>Type of transaction:</b> <p>W-withdraw; D-deposit; Empty-inner transaction</td>
</tr>
<tr>
<td>Account</td>
<td>Which account makes some transactions
<p>For a subset of accounts - the main point is to exclude transactions between these accounts from Total deposits / withdrawals.</td>
</tr>
<tr>
<td>Description</td>
<td><b>Describe type of transaction</b> 
<ul>
<li>Received from{Username}</li>
<li>Claim rewards</li>
<li>Powered up (from acct this to the same acct)</li>
<li>Powered up from{Username} (it came from another account)</li>
<li>Powered up to{Username} (to another account/not in waivio)</li>
<li>Power down (from acct this to the same acct)</li>
<li>Powered down to{Username} (to another account)</li>
<li>Powered down from{Username} (it came from another account)</li>
</ul></td>
</tr>
<tr>
<td>Memo</td>
<td>Comments to transaction</td>
</tr>
<ul>
<li>The amounts in colon,do not display if these transfers do not affect the balance</li>
<li>Power Up transactions register the value twice: minus liquid HIVE, plus Hive Power</li>   

![](https://i.imgur.com/IYgud0I.png)

</ul>



<p>Link "Back"- redirect to "Wallet" tab

![](https://i.imgur.com/BY9g3pS.png)


* write to the internal database of exemptions that this user has specified. This will only show up in reports generated by this user.
* regular (without third parties) Power Up transactions in the Advanced report must register the value twice: minus liquid HIVE, plus Hive Power
* the user must be allowed to manually remove selected records from the Deposits / Withdrawals count. To do this, add a left column with check boxes and dynamically remove marked records from Totals.
* while the data is being loaded and the TOTALS are changing, you need to write 1 "(Loading ...)", and when the data is finalized, report "(Completed)"
* add a column ± with the values D (deposit) or W (withdrawal) to indicate deposit or withdrawal transactions. Above the table, show the grand total of Deposits / Withdrawals (total includes both HIVE and HBD)
* correct the text in transactions for the transfer to Savings (1), and in the Advanced view remove the amounts from columns (2), since these transfers do not affect the balance