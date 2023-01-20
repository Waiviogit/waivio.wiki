# Install
1. Create or open table in Google Sheets https://drive.google.com/
2. Click on Extensions tab in top menu 
![image](https://user-images.githubusercontent.com/67378322/213120995-3da4e289-bcdc-45a7-bbc4-0c19074c465e.png)

3. Click on Apps Script 
![image](https://user-images.githubusercontent.com/67378322/213121088-ad2cfead-aab6-4a2a-8ba4-04eb2f04d138.png)

4. Add name (for example, Export JSON)
![image](https://user-images.githubusercontent.com/67378322/213121483-8f4ce645-e327-4b15-8da7-60ee3f6c65ab.png)

5. Delete existing code 
![image](https://user-images.githubusercontent.com/67378322/213121867-514e7e8c-097f-4030-afae-815c3d569993.png)

6. Copy script code from [here](https://github.com/Waiviogit/waivio/wiki/Export-template-script-from-Google-Sheets-to-JSON) 
![image](https://user-images.githubusercontent.com/67378322/213122718-b979e3ac-0c26-410b-8951-a5af679b45d2.png)

7. Insert code in script editor
![image](https://user-images.githubusercontent.com/67378322/213123264-7daa2822-c6f3-4f17-89b0-033e0818d9bf.png)

8. Click on Save project button
![image](https://user-images.githubusercontent.com/67378322/213123428-c65986cf-94f7-48d4-a6ec-9e49b8e56281.png)

9. Come back to your table and refresh page

10. Now, you should have new tab in top menu.
![image](https://user-images.githubusercontent.com/67378322/213123939-02dc9456-4d15-415e-bf02-8066604f83d6.png)

if the new tab does not appear. You can try to return to the script, add some comment(// comment), save again, return to the table and refresh page. Usually, when the page loads, the new tab appears later.
![image](https://user-images.githubusercontent.com/67378322/213125404-6d14fbd9-14fc-4258-9ee1-6e7fd76d45dd.png)


# Add fields to Google Sheets
1. Open [google template](https://docs.google.com/spreadsheets/d/1Z-8Hz8xGU45A7nKeMJWFsKGzx5WT5oat7SSLqFLGsSU/edit?usp=sharing) with fields and copy to your table 
<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>

asins | brand | categories | colors | dateAdded | dateUpdated | descriptions | dimension | features | imageURLs | isbn | manufacturer | merchants | mostRecentPriceAmount | mostRecentPriceCurrency | name | primaryImageURLs | sizes | weight | emails | latitude | longitude | address | city | province | postalCode | country
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
  |   | Department 1; Department 2; Department 3; | color 1; color 2; color 3; | 2023-01-11T19:12:13Z | 2023-01-12T19:12:13Z | value: description... |   | key: FieldName; value: FieldValue*key: FieldName; value: FieldValue*key: FieldName; value: FieldValue* |   |   |   | name: merchantsName |   |   |   |   | size 1; size 2 |   | test@test.test | -72.821958 | 38.59247 | test address 123 | city1 | province1 | postalCode1 | country1

2. You need to freeze the first row (View -> Freeze -> 1 row).
This is important as this is the name of the fields to be exported.
![image](https://user-images.githubusercontent.com/67378322/213129756-218b6822-d6a8-49ef-ab98-db80e3735083.png)

# Permission
1. Click Export JSON
2. Click Export JSON for this sheet
![image](https://user-images.githubusercontent.com/67378322/213131984-3f8d2931-0ae3-4d6a-aff5-71eebd712a39.png)
3. You will see Authorization Required modal window
![image](https://user-images.githubusercontent.com/67378322/213132205-46075d96-add0-4a46-bc50-3f4f1bb174be.png)
4. Click Continue
5. Complete authorization and give permission 
5. Click Export JSON one more time
6. You should see notification Running script and modal window with json

![image](https://user-images.githubusercontent.com/67378322/213132930-e4bf4bc1-44fa-4eb1-8e04-02b4f5987fc3.png)
![image](https://user-images.githubusercontent.com/67378322/213133031-5172896b-fdae-4754-a368-db8bdf958b32.png)



# Exported JSON 
"Exported JSON" modal window has: 
- direct link to download the file to your google drive;
- json - that was created by script.

**Every time when script is running, file is created on your Google Drive.** Even if you edit the same table, every time file will be created. So, don't forget to delete unnecessary files from your Google Drive that were created in this way.


# Table fields
|Field name|Example Value| Description|
|---|---|--|
|`asins`|![image](https://user-images.githubusercontent.com/67378322/213658601-68c7e464-e25f-47b9-a195-f4a145788273.png)|The ASIN (Amazon identifier) used for this product.<br> Field type: string|
|`brand`|![image](https://user-images.githubusercontent.com/67378322/213659015-21d6a416-b09a-40a6-9949-9aba7db8e139.png)|The brand name of this product. <br>Field type: string|
|`categories`|![image](https://user-images.githubusercontent.com/67378322/213660538-41ae7d46-3c0d-4c79-98d9-d1edc161c84a.png)|A list of departments where the product can be found. <br>**Each department must be separated by ";"**. <br>There is no need to put a ";" after the last department.<br>Field type: array|
|`colors`|![image](https://user-images.githubusercontent.com/67378322/213661115-35eca7c2-4135-4d99-b8ea-6732a33c83c8.png)|A list of colors available for this product. <br>That will be options with "color" category name. <br>**Each color must be separated by ";"**. <br>There is no need to put a ";" after the last color.<br>Field type: array|
|`dateAdded`|![image](https://user-images.githubusercontent.com/67378322/213662839-269aa01a-527e-42c2-a4a5-b74739be09fc.png)|The date this product was first added.<br>Field type: date|
|`dateUpdated`|![image](https://user-images.githubusercontent.com/67378322/213662922-f599cdb2-5252-4fc3-a75e-8b582bb6d51f.png)|The most recent date this product was updated.<br>Field type: date|
|`descriptions`|![image](https://user-images.githubusercontent.com/67378322/213664911-dc513b82-26ac-44d8-85e8-d3713cdbeaf5.png)|The description for this product. <br> **Mandatory prefix to the beginning of the description "value: ".** <br>_(*This is related to the field type, the prefix will not be displayed<br> in the final result of the exported description.)_  <br><br>Field type: nested |
|`dimension`|![image](https://user-images.githubusercontent.com/67378322/213665131-94e7b0e3-1960-4be4-876c-50fcdbcfe980.png)|The length, width, and height of this product. Units included. <br>Field type: string|
|`features`||A list of features associated with this product. <br> The feature list can be collected from specific feature sections available on product listings for the product. <br> Key associated with fields: <ul><li>`Parent ASIN` - Group ID </li><li>`Age Range` - reading age for **book** type</li><li>`Publication Date` - publication date for **book** type</li><li>`Number of Pages` - number of pages for **book** type</li><li>`Author` - author for **book** type </li><li>`Publisher` - publisher for **book** type</li><li>`Language` - book language for **book** type</li><li>`Format` - that will be options with "format" category name. </li></ul>|
||||
||||
||||
||||
||||
||||


# Recommendation
- Use Google account when you don't have important files - because, every time when script is running, a file is created on your Google Drive. So from time to time you will need to clear the space. (Script running after you click "Export JSON for this sheet").

