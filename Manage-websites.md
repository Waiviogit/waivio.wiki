In this mode, the user can activate and stop their sites, view the current statistics of daily active users (DAU) and the overall balance.

One balance for all sites (similar to Rewards campaigns). If a user needs different balances for different sites, they can open additional accounts.

Payment and calculations for hosting are made in HBD to the account: ** waivio.hosting **.

The price for web hosting is calculated every day according to the number of daily active users, but not less than the set minimum price for the day. That is, a counter is kept for each site and once a day the counter value is recorded in the blockchain as a billing transaction, and the counter is updated.

![image](https://user-images.githubusercontent.com/42100432/93005386-4df89600-f505-11ea-827a-90a314278d65.png)


For discussion: maybe there are other metrics that would reflect the load on the site well and would be easier to calculate?

**Price:**

- per active user: HBD 0.005 / day
- but not less than HBD 1 / day

That is, sites with less than 200 DAU pay a fixed price of $ 1 / day. The price does not depend on the number of objects on the site.
And in the initial version, the price does not depend on the chosen website template.


**Overdue:**

While the balance is positive, everything is working as usual. If the balance goes negative, then all traffic is simply sent to the underlying website (e.g. dining.gifts).  


**Notifications:**

As the balance decreases, we start sending notifications: 3 months in advance, 2 months in advance, 1 month in advance, 3 weeks in advance, 2 weeks in advance, in 1 week, then every day. After the occurrence of negative debt, we send a notification about the stop of the site every day for 7 days. At this point, we will stop sending notifications.


> Warning: website account balance may run out in 3 months 
> 
> Attention! All your websites are now suspended due to the negative balance on your website account.
> 
> (click on notifications takes user to Tools / Websites / Manage)


**Deactivate**

The user can stop the website at any time. All traffic is redirected to the base site (with standard objects). The name of the site remains with the user who created it for another 6 months. After which this name will disappear from his account and become available to others.

------

> Website management:
> Prices: 
> -	0.005 HBD per day per active user;
> -	Minimum 1 HBD per day.
> Daily active users (DAU) is the total number of website visitors that engage with the desktop or mobile version of the site from a single device or a browser. The user who visits the website using multiple devices or browsers will be counted multiple times.
> 
> Account balance (HBD)
> * Daily active users are averaged over the last 7 days. 
> ** If the account balance becomes negative, all websites will be suspended. The user is responsible for ensuring that the account balance remains positive. The estimate of the Days remaining is based on the current website usage and is subject to change. 
>  
> Websites:
> Create a website
> 



***
Page for managing websites.

|`TITLE`|Manage websites|
|--|--|
|`PRICE`|text about price for sites: <br><br>**Active website pricing:**<ul><li>0.005 HBD per day per active user;</li><li>Minimum 1 HBD per day.</li></ul> **Inactive website pricing:**<ul><li>0.2 HBD per day;</li></ul>|
|`EXPLANATION`|Explanation about price: <br><br>Daily active users (DAU) is the total number of website visitors that engage with the desktop or mobile version of the site from a single device or a browser. The user who visits the website using multiple devices or browsers will be counted multiple times.|
|`PAY`||
|`TABLE_PRICE`||
|`NOTES`||
|`SITES_TABLE`||