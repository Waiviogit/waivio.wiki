Technology for detecting fraud attempts in reviews. The tab displays the results of the Fraud detection assistant.
<br>Page for displaying campaigns where “dubious” photos were identified in review.

A tab is added under the Rewards / Campaigns section and is accompanied by a disclaimer stating that this is an experimental service only and should not be relied upon.

If no cases are found, then the message is displayed: "Fraud attempts have not been detected."

The selection of cards is limited to 30 days.

At the moment, the check is carried out as follows:

<ol><li>the models of the devices on which the pictures for the review were taken are compared, if they differ, the user is suspected of fraud.</li>

<li>if the image has gps coordinates, then it is checked that they are made within a radius of 1 km from the restaurant (provided that the object has a map)</li>

<li>the date of creation of the image is checked - it must be no earlier than 14 days before the reservation of the company.</li>

<br>1st two digits - code, 2nd last random. <br>Code:
<br>01 - metadata is missing on all photos;
<br>02 - metadata is missing in one of the photos;
<br>03 - photo resolutions differ (no triggering on vertical / horizontal);
<br>04 - the dates are different in the pictures;
<br>05 - GPS coordinates are different in the pictures;
<br>06 - pictures taken by devices with different IDs;
<br>07 - the date on the photo differs from the post date by 14 or more days;
<br>08 - GPS coordinates more than 1 km from the object.


||Page elements|
|---|---|
|`Title`|"Fraud detection assistant"|
|`Description`| "**Disclaimer**: This is an experimental service with limited capabilities and is provided "as is", without any guarantees regarding its effectiveness in identifying potential fraud attempts. All submissions must be manually reviewed and verified by the campaign sponsor."|
|`Sorting`|Sort by <ul><li>Reservation</li><li>Action (date)</li></ul>|
|`Cards`| [secondary cards](https://github.com/Waiviogit/waivio/wiki/Secondary-card) with status "Completed" are displayed.|
|`Codes`|codes with the reason for suspicion of fraud are displayed, under the comment field.|

![image](https://user-images.githubusercontent.com/67378322/224935974-59400359-a848-4086-8ca8-b70b0539b69e.png)


### Additional information
- [reviews / fraud] Fix fraud detection: webp images are not correctly processed by fraud tools, and errors with 1xx occur all the time. [#7363](https://github.com/Waiviogit/waivio/issues/7363)
- [earn / descriptions] Update text description on different pages using AI. [#8018](https://github.com/Waiviogit/waivio/issues/8018)