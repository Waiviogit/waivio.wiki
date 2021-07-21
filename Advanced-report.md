You can make a report on all transactions in which the user participates. It is possible to generate reports for several users, exclude transactions from the total withdrawal of the amount.

![2021-07-21_17-16](https://user-images.githubusercontent.com/67378322/126504366-7611c22a-c45a-4f00-8503-b88bb85392c1.png)

<p><b>Advanced reports - page where user can get extra information about it's own or anyone else`s account transactions</p></b>
<p>Link "Back"- redirect to "Wallet" tab

![](https://i.imgur.com/BY9g3pS.png)

<p><b>Required fields:</b>

![](https://i.imgur.com/uxZHzJg.png)

<ul>
<li>Accounts: - chose one or multiple accounts</li>
<li>From: - First date of report</li>
<li>To: - Last date of report</li></ul>
<b>Placeholders:</b><ul>
<li>"Accounts" filed - "Find users"</li>
<li>"From" filed - "Select start date"</li> 
<li>"To" filed - "Select end date"</li> </ul>

<p>"X" button - cancel chosen users 

![](https://i.imgur.com/BdsBFBF.png)



<p><b>Prompts:</b><ul>
<li><p>"If multiple accounts are included in the report, transactions between the specified accounts are excluded from the totals calculations for withdrawals and deposits."</li>
<li><p>"X) - Use this field to exclude an entry from the totals calculation."</li>
<li><p>"Disclaimer: The information provided by this site, including financial reports, is provided on an ""as is"" basis with no guarantees of completeness, accuracy, usefulness or timeliness. Waivio Technologies Inc. assumes no responsibility or liability for any errors or omissions in the content of this site."</li>



<p>"Calendar" button - open modal window  

![](https://i.imgur.com/GcawDE2.png)

Base currency - dropdown where user can choose which kind of currency should be counted 
<p>USD or CAD

![](https://i.imgur.com/aqoP6Ae.png)

<p>"Account creation" button - Chose date when account was created 
In case of there are several accounts, the earliest date will be chosen
The calendar close after clicking on the button "Account creation"
![](https://i.imgur.com/soD5agX.png)

<p>"Today" button - Chose today's date

![](https://i.imgur.com/r1leJTA.png)


<p>"X" button in From/To field - clean a field 

![](https://i.imgur.com/Hn6GQgR.png)

<p>"Navigation" buttons - change month in the calendar

![](https://i.imgur.com/YbOWdEc.png)

 
"Submit" button - confirm chosen data 

![](https://i.imgur.com/kHlbonF.png)

<p>"Summary string" - describe total amount of withdrew and deposit HIVE

![](https://i.imgur.com/kss0s1d.png)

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
