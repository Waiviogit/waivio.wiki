This information explains how to create a JSON file to export a **Link object type** from Google Sheets for importing into Waivio.

- [Set Up Script in Google Sheets](https://github.com/Waiviogit/waivio/wiki/Link-export-template-from-Google-Sheets-to-JSON#set-up-script-in-google-sheets)

- [Add Fields Template to Google Sheets](https://github.com/Waiviogit/waivio/wiki/Link-export-template-from-Google-Sheets-to-JSON#add-fields-template-to-google-sheets)

- [Grant Permissions to Execute the Script](https://github.com/Waiviogit/waivio/wiki/Link-export-template-from-Google-Sheets-to-JSON#grant-permissions-to-execute-the-script)

- [About the Exported JSON Modal Window](https://github.com/Waiviogit/waivio/wiki/Link-export-template-from-Google-Sheets-to-JSON#about-the-exported-json-modal-window)

- [About Table Fields](https://github.com/Waiviogit/waivio/wiki/Link-export-template-from-Google-Sheets-to-JSON#about-table-fields)

- [Recommendation](https://github.com/Waiviogit/waivio/wiki/Link-export-template-from-Google-Sheets-to-JSON#recommendation)

- [Links](https://github.com/Waiviogit/waivio/wiki/Link-export-template-from-Google-Sheets-to-JSON#links) 

# Set Up Script in Google Sheets
1. Create or open a table in Google Sheets by visiting https://drive.google.com/
2. Click on Extensions tab in top menu 

![image](https://user-images.githubusercontent.com/67378322/213699748-83c625df-c4d2-419a-92bf-fd608d728789.png)

3. Click on Apps Script 

![image](https://user-images.githubusercontent.com/67378322/213700307-9a4f3d84-c4d2-4e04-8325-db2460feb1fe.png)

4. Add name (for example, Export JSON)

![image](https://user-images.githubusercontent.com/67378322/213700981-76ed4740-73d9-4ffc-a0f8-8c872af707f5.png)

5. Delete existing code 

![image](https://user-images.githubusercontent.com/67378322/213700694-320d64ed-5152-42be-a13d-cf15a44ce132.png)

6. Copy script code from [here](https://github.com/Waiviogit/waivio/wiki/Link-export-template-script-from-Google-Sheets-to-JSON) 

![image](https://github.com/user-attachments/assets/89c07402-ac40-40ed-9ed8-5d1051aac0dd)

7. Insert code in script editor

![image](https://user-images.githubusercontent.com/67378322/213702302-f5c8f640-1149-47bf-b7ee-291514337c8a.png)

8. Click on Save project button

![image](https://user-images.githubusercontent.com/67378322/213702387-ed0ae059-6717-46e1-9456-48637dbd8d6e.png)

9. Come back to your table and refresh page

10. Now, you should have new tab in top menu.

![image](https://user-images.githubusercontent.com/67378322/213702671-14b60de1-f475-4a56-8b15-5431be5b9f3b.png)

If the new tab does not appear, refresh the page once more. Alternatively, you can return to the script, add a comment (e.g., // comment), save it, then return to the table and refresh the page. Typically, the new tab will appear after the page loads.

![image](https://user-images.githubusercontent.com/67378322/213703154-de03fcee-8a44-41dc-9e0c-6344e76c452f.png)


# Add Fields Template to Google Sheets
1. Open [Google template](https://docs.google.com/spreadsheets/d/1qzHBeC86zdIHD9mdzcHVyJtIQ3bKwO1dFW3V2XpdcvI/edit?usp=sharing) with fields and copy to your table.

2. You need to freeze the first row (View -> Freeze -> 1 row).
This is important as this is the name of the fields to be exported.

![image](https://user-images.githubusercontent.com/67378322/213704121-e711629f-0e2f-4308-912f-5390145b68d6.png)

# Grant Permissions to Execute the Script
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



# About the Exported JSON Modal Window 
"Exported JSON" modal window has: 
- direct link to download the file, leads to your google drive;
- json - that was created by script.

**Every time when script is running, file is created on your Google Drive.** Even if you edit the same table, every time file will be created. So, don't forget to delete unnecessary files from your Google Drive that were created in this way.

![image](https://user-images.githubusercontent.com/67378322/213723060-33179063-084e-4b90-8c04-3fe04fac3722.png)



# About Table Fields
1st line of the table - these are the names of the fields, each next is a separate object:

2nd - object #1

3rd - object #2

4th - object #3

etc.

![image](https://user-images.githubusercontent.com/67378322/213713413-427b73c2-bfdf-43da-8f28-0b13cbdd8ec5.png)

Below, table of all fields from the template.

Quick summary:
Pay attention to fields: 
- `imageURLs` - because different items should be separated by ";".


|Field Name|Example Value| Description|
|:---:|:---:|--|
|`primaryImageURLs`|![image](https://github.com/user-attachments/assets/5fed8cbe-3525-4f98-b587-b78359204947)|The link's avatar. <br>Field type: array.|
|`fieldDescription`|![image](https://github.com/user-attachments/assets/a3524fa5-8a68-4f07-8cc7-596fbd6c87c8)|The description for this link. <br>Field type: nested. |
|`imageURLs`|![image](https://github.com/user-attachments/assets/8603d528-c3e8-4baa-84d9-bf236693d129)|A list of image URLs for this link. <br>**Each URL must be separated by ";"**. <br>There is no need to put a ";" after the last URL.<br>Field type: array.|
|`name`|![image](https://user-images.githubusercontent.com/67378322/227925813-224a03a5-6a66-4dbd-9694-04c7b6a1a9e2.png)|The link's name.<br>Field type: string.|
|`fieldTitle`|![image](https://github.com/user-attachments/assets/b69ae550-00bf-465c-b25d-4cf619a62fca)|The title for this link. <br>Field type: string.|
|`fieldUrl`|![image](https://github.com/user-attachments/assets/84e88ac0-9d80-49ef-8b54-81d202e2fbdc)|The URL value for URL link field. <br>Field type: string.|



# Recommendation
- Use a Google account when you don't have important files stored there. Each time the script runs, it creates a file on your Google Drive, so you'll need to clear space periodically (the script runs after you click "Export JSON for this sheet").
- Do not change the field names in the first row, as they are already correct.
- Do not change the field order or delete columns, as the script relies on the location index.
- It is not necessary to fill in all cells. Empty cells will be skipped.

# Links
- [Link export template script from Google Sheets to JSON](https://github.com/Waiviogit/waivio/wiki/Link-export-template-script-from-Google-Sheets-to-JSON)
- [Fields template Google Sheets](https://docs.google.com/spreadsheets/d/1qzHBeC86zdIHD9mdzcHVyJtIQ3bKwO1dFW3V2XpdcvI/edit?usp=sharing)
- [Additional set up script instruction](https://thenewstack.io/how-to-convert-google-spreadsheet-to-json-formatted-text/)

Export **product** type:
- [Product export template from Google Sheets to JSON](https://github.com/Waiviogit/waivio/wiki/Export-template-from-Google-Sheets-to-JSON)
- [Product export template script from Google Sheets to JSON](https://github.com/Waiviogit/waivio/wiki/Export-template-script-from-Google-Sheets-to-JSON)
