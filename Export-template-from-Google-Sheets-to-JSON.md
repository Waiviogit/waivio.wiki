- [Set up script to Google Sheets](https://github.com/Waiviogit/waivio/wiki/Export-template-from-Google-Sheets-to-JSON#set-up)

- [Add fields template to Google Sheets](https://github.com/Waiviogit/waivio/wiki/Export-template-from-Google-Sheets-to-JSON#add-template-to-google-sheets)

- [Give permissions to execute the script](https://github.com/Waiviogit/waivio/wiki/Export-template-from-Google-Sheets-to-JSON#permission)

- [About Exported JSON modal window](https://github.com/Waiviogit/waivio/wiki/Export-template-from-Google-Sheets-to-JSON#exported-json)

- [About table fields](https://github.com/Waiviogit/waivio/wiki/Export-template-from-Google-Sheets-to-JSON#table-fields)

- [Recommendation](https://github.com/Waiviogit/waivio/wiki/Export-template-from-Google-Sheets-to-JSON#recommendation)

- [Links](https://docs.google.com/spreadsheets/d/1Z-8Hz8xGU45A7nKeMJWFsKGzx5WT5oat7SSLqFLGsSU/edit?usp=sharing) 

# Set up
1. Create or open table in Google Sheets https://drive.google.com/
2. Click on Extensions tab in top menu 

![image](https://user-images.githubusercontent.com/67378322/213699748-83c625df-c4d2-419a-92bf-fd608d728789.png)

3. Click on Apps Script 

![image](https://user-images.githubusercontent.com/67378322/213700307-9a4f3d84-c4d2-4e04-8325-db2460feb1fe.png)

4. Add name (for example, Export JSON)

![image](https://user-images.githubusercontent.com/67378322/213700981-76ed4740-73d9-4ffc-a0f8-8c872af707f5.png)

5. Delete existing code 

![image](https://user-images.githubusercontent.com/67378322/213700694-320d64ed-5152-42be-a13d-cf15a44ce132.png)

6. Copy script code from [here](https://github.com/Waiviogit/waivio/wiki/Export-template-script-from-Google-Sheets-to-JSON) 

![image](https://user-images.githubusercontent.com/67378322/213701730-7b436f4c-94e0-412c-b9fe-53386273a3fe.png)

7. Insert code in script editor

![image](https://user-images.githubusercontent.com/67378322/213702302-f5c8f640-1149-47bf-b7ee-291514337c8a.png)

8. Click on Save project button

![image](https://user-images.githubusercontent.com/67378322/213702387-ed0ae059-6717-46e1-9456-48637dbd8d6e.png)

9. Come back to your table and refresh page

10. Now, you should have new tab in top menu.

![image](https://user-images.githubusercontent.com/67378322/213702671-14b60de1-f475-4a56-8b15-5431be5b9f3b.png)

if the new tab does not appear. Refresh page one more time or you can try to return to the script, add some comment(// comment), save again, return to the table and refresh page. Usually, when the page loads, the new tab appears later.

![image](https://user-images.githubusercontent.com/67378322/213703154-de03fcee-8a44-41dc-9e0c-6344e76c452f.png)


# Add template to Google Sheets
1. Open [google template](https://docs.google.com/spreadsheets/d/1Z-8Hz8xGU45A7nKeMJWFsKGzx5WT5oat7SSLqFLGsSU/edit?usp=sharing) with fields and copy to your table.

2. You need to freeze the first row (View -> Freeze -> 1 row).
This is important as this is the name of the fields to be exported.

![image](https://user-images.githubusercontent.com/67378322/213704121-e711629f-0e2f-4308-912f-5390145b68d6.png)

# Permission
1st time after clicking on "Export JSON for this sheet" you need to give permission to the script.

1. Click Export JSON
2. Click Export JSON for this sheet

![image](https://user-images.githubusercontent.com/67378322/213705238-31509656-8891-43c1-9c8d-185623ca1843.png)

3. You will see Authorization Required modal window

![image](https://user-images.githubusercontent.com/67378322/213705389-53bed02b-ee93-46ed-8411-c20499d03146.png)

4. Click Continue
5. Complete authorization and give permission 
5. Click Export JSON one more time
6. You should see notification Running script and modal window with json

![image](https://user-images.githubusercontent.com/67378322/213132930-e4bf4bc1-44fa-4eb1-8e04-02b4f5987fc3.png)

![image](https://user-images.githubusercontent.com/67378322/213133031-5172896b-fdae-4754-a368-db8bdf958b32.png)



# Exported JSON 
"Exported JSON" modal window has: 
- direct link to download the file, leads to your google drive;
- json - that was created by script.

**Every time when script is running, file is created on your Google Drive.** Even if you edit the same table, every time file will be created. So, don't forget to delete unnecessary files from your Google Drive that were created in this way.

![image](https://user-images.githubusercontent.com/67378322/213723060-33179063-084e-4b90-8c04-3fe04fac3722.png)



# Table fields
1st line of the table - these are the names of the fields, each next is a separate object:

2nd - object #1

3rd - object #2

4th - object #3

etc.

![image](https://user-images.githubusercontent.com/67378322/213713413-427b73c2-bfdf-43da-8f28-0b13cbdd8ec5.png)

Below, table of all fields from the template.

Quick summary:
Pay attention to fields: 
- `categories`, `imageURLs` - because different items should be separated by ";".
- `features` - format for recording: `key: Feature Name; value: Feature description*`, key from value must be separated by ";", each feature must be separated by "*".
- `waivio_tags` - format for recording: `key: Tag category; value: Tag*`, key from value must be separated by ";", each line must be separated by "*".


|Field Name|Example Value| Description|
|:---:|:---:|--|
|`asins`|![image](https://user-images.githubusercontent.com/67378322/213658601-68c7e464-e25f-47b9-a195-f4a145788273.png)|The ASIN (Amazon identifier) used for this product.<br> Field type: string|
|`brand`|![image](https://user-images.githubusercontent.com/67378322/213659015-21d6a416-b09a-40a6-9949-9aba7db8e139.png)|The brand name of this product. <br>Field type: string|
|`brandLink`|![image](https://user-images.githubusercontent.com/67378322/213659015-21d6a416-b09a-40a6-9949-9aba7db8e139.png)|The permlink to existing business object. <br>Field type: string <br><br> Permlink is a unique object identifier. Can be seen in the link. ![image](https://user-images.githubusercontent.com/67378322/227524389-5bd49279-c2ab-41c6-baf4-608422bf73bc.png)|
|`categories`|![image](https://user-images.githubusercontent.com/67378322/213660538-41ae7d46-3c0d-4c79-98d9-d1edc161c84a.png)|A list of departments where the product can be found. <br>**Each department must be separated by ";"**. <br>There is no need to put a ";" after the last department.<br>Field type: array <br><br> **In order to successfully import objects such as a book and a restaurant, the relevant department must be in the list of categories (Books, Restaurant).**|
|`colors`|![image](https://user-images.githubusercontent.com/67378322/227525672-3be985c0-71bc-49a8-acff-a931e2148aea.png)|A list of colors available for this product. <br>That will be options with "Color" category name. <br>**Only one color option can be added**. <br>Field type: array|
|`dateAdded`|![image](https://user-images.githubusercontent.com/67378322/213662839-269aa01a-527e-42c2-a4a5-b74739be09fc.png)|The date this product was first added.<br>Field type: date|
|`dateUpdated`|![image](https://user-images.githubusercontent.com/67378322/213662922-f599cdb2-5252-4fc3-a75e-8b582bb6d51f.png)|The most recent date this product was updated.<br>Field type: date|
|`descriptions`|![image](https://user-images.githubusercontent.com/67378322/227526082-3efa80cf-0920-4eca-a8f3-75b2785d7518.png)|The description for this product. <br>Field type: nested |
|`dimension`|![image](https://user-images.githubusercontent.com/67378322/213665131-94e7b0e3-1960-4be4-876c-50fcdbcfe980.png)|The length, width, and height of this product. Units included. <br>Field type: string|
|`features`|![image](https://user-images.githubusercontent.com/67378322/213717047-56636bc4-5efe-435c-b1cb-c7da1ebc2fc1.png)|A list of features associated with this product. <br> The feature list can be collected from specific feature sections available on product listings for the product. Format for recording features: <br>`key: Feature Name; value: Feature description*`<br><br>**Key from value must be separated by ";"**.<br>**Each feature must be separated by "*"**. <br><br> Key associated with fields: <ul><li>`Parent ASIN` - Group ID </li><li>`Age Range` - reading age for **book** type</li><li>`Publication Date` - publication date for **book** type</li><li>`Number of Pages` - number of pages for **book** type</li><li>`Author` - author for **book** type </li><li>`Publisher` - publisher for **book** type</li><li>`Language` - book language for **book** type</li><li>`Format` - that will be options with "format" category name for **book** type. </li></ul> <br>Other keys will be written in features (list of characteristics). <br><br> Field type: nested|
|`groupId`|![image](https://user-images.githubusercontent.com/67378322/227526896-4396adab-675f-46de-bbf3-cfcf03f0a907.png)|The Group ID used for this product.<br> Field type: string|
|`imageURLs`|![image](https://user-images.githubusercontent.com/67378322/213688134-025d1cb3-586b-4f56-ac73-57e06c7a6037.png)|A list of image URLs for this product. <br>**Each url must be separated by ";"**. <br>There is no need to put a ";" after the last url.<br>Field type: array|
|`isbn`|![image](https://user-images.githubusercontent.com/67378322/213688417-564fbbf0-81ba-4224-8eb5-74029c42d524.png)|The ISBN code for this product.<br> Field type: string|
|`manufacturer`|![image](https://user-images.githubusercontent.com/67378322/213689483-23048ad7-e6e3-4e29-b52d-a14ec8120524.png)|The manufacturer of this product.<br>Field type: string|
|`manufacturerLink`|![image](https://user-images.githubusercontent.com/67378322/227883969-dd3ae260-b21d-49a9-9634-3a6bd5291b3c.png)|The permlink to existing business object. <br>Field type: string <br><br> Permlink is a unique object identifier. Can be seen in the link. ![image](https://user-images.githubusercontent.com/67378322/227524389-5bd49279-c2ab-41c6-baf4-608422bf73bc.png)|
|`merchants`|![image](https://user-images.githubusercontent.com/67378322/227888829-a8ac1b06-75ba-41d8-bff4-498d39be7dd1.png)|The merchant name of this product.<br>Field type: nested|
|`merchantLink`|![image](https://user-images.githubusercontent.com/67378322/227884606-16efd030-6237-4e0a-9c1d-1ca035b5fa4f.png)|The permlink to existing business object. <br>Field type: string <br><br> Permlink is a unique object identifier. Can be seen in the link. ![image](https://user-images.githubusercontent.com/67378322/227524389-5bd49279-c2ab-41c6-baf4-608422bf73bc.png)|
|`mostRecentPriceAmount`|![image](https://user-images.githubusercontent.com/67378322/213690578-75792aca-7c51-4e3d-93bb-42f021a90491.png)|The product's most recent price amount scraped.<br>Field type: float|
|`mostRecentPriceCurrency`|![image](https://user-images.githubusercontent.com/67378322/213690782-7a39c41b-90a6-4fb7-bdee-239199f1d7a7.png)|The currency listed for mostRecentPriceAmount.<br>Field type: string|
|`name`|![image](https://user-images.githubusercontent.com/67378322/213691101-ef1f8af4-9369-4116-ae56-162cd893873d.png)|The product's name.<br>Field type: string|
|`primaryImageURLs`|![image](https://user-images.githubusercontent.com/67378322/213691524-e2763ea2-e420-40db-86cb-34c78668f897.png)|The product's avatar. <br>Field type: array|
|`sizes`|![image](https://user-images.githubusercontent.com/67378322/227885034-dce3afaf-5454-4d08-ba29-f04d3d2879cc.png)|A list of sizes available for this product. <br>That will be option with "Size" category name.<br>**Only one size option can be added**.<br>Field type: array|
|`waivio_tags`|![image](https://user-images.githubusercontent.com/67378322/227885818-ef5e2c8c-7e48-4e09-b33d-11a7bd218357.png)|A list of tags with tag categories associated with this product. Format for recording tags: <br>`key: Category Tag Name; value: Tag*`<br><br>**Key from value must be separated by ";"**.<br>**Each tag must be separated by "*"**. <br> Value can have only one option. Therefore, in order to add several tags to one category tag, they need to be recorded separately.<br> Field type: nested|
|`weight`|![image](https://user-images.githubusercontent.com/67378322/213692045-3769070e-fe2a-4f9c-83f8-34cd71bec987.png)|The weight of the product. Units included.<br>Field type: string|


***


|||Only for restaurant object type|
|---|---|---|
|`emails`|![image](https://user-images.githubusercontent.com/67378322/213692427-fb1cc686-d162-468f-a40a-5aabe171677e.png)|The email of the restaurant. <br> **Only for restaurant type** <br>Field type: string|
|`latitude`|![image](https://user-images.githubusercontent.com/67378322/213692840-582c2758-8c20-4ed1-b79c-56f2b9649a3e.png)|The latitude of the restaurant map coordinate. In order to add map update.<br> **Only for restaurant type** <br>Field type: float|
|`longitude`|![image](https://user-images.githubusercontent.com/67378322/213692885-ba10506d-348d-4b0b-b84e-60dfdb7ceda2.png)|The longitude of the restaurant map coordinate. In order to add map update. <br> **Only for restaurant type**<br>Field type: float|
|address|![image](https://user-images.githubusercontent.com/67378322/213693394-06eefead-0500-498c-8f23-babf8c4e005e.png)|The address of the restaurant.<br> **Only for restaurant type** <br>Field type: string|
|city|![image](https://user-images.githubusercontent.com/67378322/213693625-1cb07d08-bd35-4c21-a9ec-039b88db9b0a.png)|The city of the restaurant.<br> **Only for restaurant type** <br>Field type: string|
|province|![image](https://user-images.githubusercontent.com/67378322/213693696-1ab0cbe7-adf1-4c0f-9171-a1e5791b6ed9.png)|The province of the restaurant.<br> **Only for restaurant type** <br>Field type: string|
|postalCode|![image](https://user-images.githubusercontent.com/67378322/213693774-6164f130-efd3-4186-ab39-9b2074c48f3a.png)|The postal code of the restaurant.<br> **Only for restaurant type** <br>Field type: string|
|country|![image](https://user-images.githubusercontent.com/67378322/213693846-6cd56de2-b3dd-4efd-98a0-06c0579e8726.png)|The country of the restaurant.<br> **Only for restaurant type** <br>Field type: string|

# Recommendation
- Use Google account when you don't have important files - because, every time when script is running, a file is created on your Google Drive. So from time to time you will need to clear the space. (Script running after you click "Export JSON for this sheet").
- In order to successfully import objects such as a book and a restaurant, the relevant department must be in the list of `categories` (Books, Restaurant).
- Do not use ";" as a value in the field, if its `categories`, `colors`, `features`, `sizes`, `waivio_tags` because it is a separator for these fields. Use only as separator.
- Do not use "*" as a value in the field, if its `features`, `waivio_tags` because it is a separator for these fields. Use only as separator.
- Don't change field names in first row, because there are correct field names.
- Don't change field order and don't delete columns, because the script is guided by the location index.
- It is not necessary to fill in all cells. Empty cells will be skipped.

# Links
- [Export template script from Google Sheets to JSON](https://github.com/Waiviogit/waivio/wiki/Export-template-script-from-Google-Sheets-to-JSON)
- [Fields template Google Sheets](https://docs.google.com/spreadsheets/d/1Z-8Hz8xGU45A7nKeMJWFsKGzx5WT5oat7SSLqFLGsSU/edit?usp=sharing)
- [Additional set up script instruction](https://thenewstack.io/how-to-convert-google-spreadsheet-to-json-formatted-text/)
