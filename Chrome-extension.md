## General information
The Chrome extension page provides details on how to use the Waivio Chrome Extension.
The **Waivio Chrome Extension** is a browser extension designed to efficiently scrape Amazon, Sephora, and Walmart pages and extract crucial information tailored to Waivio's requirements. Currently working for Chrome and Brave browsers.

Location: Tools -> Data management -> Chrome extension.

Text: 
```
Chrome extension
The Waivio Chrome Extension is a browser tool designed to efficiently scrape Amazon, Sephora, and Walmart pages to extract crucial information tailored to Waivio's requirements. By effortlessly parsing through a product page, this extension gathers relevant data such as product names, prices, avatars, and more. After processing the collected information, it generates a compatible output file.
```

```
Installation instruction:
1. Download the archive file (.zip, .tar).
2. Extract the contents of the archive into a chosen folder.
3. Open the Chrome extensions page by navigating to chrome://extensions/ in your browser.
4. Enable Developer Mode by toggling the switch located in the top-right corner of the page.
5. Click the "Load unpacked" button.
6. Locate and select the extension directory containing the previously downloaded file.
7. The Waivio Chrome Extension should now appear on your extensions page, ready for use.
```

Where `.zip` and .tar - links to download the file.


```
Version:
Current version: 1.1.4

Download file.zip
Download file.tar

Please note that after each of our updates, you need to reinstall the extension or refresh the file and extension to use the most current version.
The Waivio Chrome Extension original repository[ GitHub](https://github.com/Waiviogit/waivio-import-extension).
```
Where:
- Current version: {1.1.4} - automatically pulls up the current version 
- Download file.zip - button to download the file in .zip format.
- Download file.tar - button to download the file in .tar format.

```
Extension features:
Create JSON: users can receive a .json file containing the page information.
Create XLSX: users can download an .xlsx file in a tabular format.
Copy to clipboard: page information can be copied to the clipboard for easy insertion into Google Sheets. This option copies the data without field names.
Scan for ASINs: tool can scan any Amazon URL and extract ASIN numbers of products from that webpage. It generates a search query for Datafiniti's product search API tab, downloads the file, and also instantly copies the information to the clipboard.
Upload to Waivio: tool scans the URL, generates the required file, and immediately initiates the import to Waivio under the currently logged-in user.
Create post draft: tool can create a post based on a YouTube video using chatGPT.
Create recipe draft: tool can generate a recipe post based on a YouTube video using ChatGPT.
Re-post: tool can create a post draft using video content without rewriting it, allowing the user to publish it directly on Waivio.
```


![image](https://github.com/Waiviogit/waivio/assets/67378322/7999f476-e08b-448c-b79f-5409813a4210)


![Extension on Retails sites image example](https://github.com/user-attachments/assets/28f7d02c-6c4e-4b62-9d53-a12855197634)
![Extension on YouTube sites image example](https://github.com/user-attachments/assets/e12c0f03-41b0-4bf4-b6f5-aaba5b31c499)




## Create JSON
This functionality creates a .json file in a format suitable for further successful import to Waivio. Base fields template [here](https://github.com/Waiviogit/waivio/wiki/Export-template-from-Google-Sheets-to-JSON).

![image](https://github.com/Waiviogit/waivio/assets/67378322/0be46280-7e2c-4483-9ee5-2951ef23da11)

![image](https://github.com/Waiviogit/waivio/assets/67378322/1d51228b-0148-41b2-a5dd-d850f76b591d)

![image](https://github.com/Waiviogit/waivio/assets/67378322/eef8638b-eb17-4eb0-a8b4-55863816a2e5)

## Create XLSX
This functionality creates a table file in a format suitable for further successful import to Waivio. Base fields template [here](https://github.com/Waiviogit/waivio/wiki/Export-template-from-Google-Sheets-to-JSON). This is to give the user control over the product data and provide the ability to edit the information before importing it.

![image](https://github.com/Waiviogit/waivio/assets/67378322/40604a6a-42c2-4189-af4b-ce58ce8fb5bc)

![image](https://github.com/Waiviogit/waivio/assets/67378322/1fc1ab9f-5707-4e40-8b1b-dbc93d34f2ad)

![image](https://github.com/Waiviogit/waivio/assets/67378322/f6baa577-1667-498e-ae35-f99af30a7c95)

## Copy to clipboard
This functionality copies the information to the clipboard so that it can be pasted into a pre-existing table template. Therefore, only the values are copied, and the field names are not copied. Base fields template [here](https://github.com/Waiviogit/waivio/wiki/Export-template-from-Google-Sheets-to-JSON).

![image](https://github.com/Waiviogit/waivio/assets/67378322/17b6c069-bcf9-4c2f-b7d3-96fef6df5342)

![image](https://github.com/Waiviogit/waivio/assets/67378322/8cfc0e6b-7f82-4d52-8733-00fa2d906580)

![image](https://github.com/Waiviogit/waivio/assets/67378322/65647cc4-222d-4acd-b896-ddc9fa4eb31f)


## Scan for ASINs
This functionality scans any Amazon URL and extract ASIN numbers of products from that webpage. It generates a search query for Datafiniti's product search API tab, downloads the file, and also instantly copies the information to the clipboard.

![image](https://github.com/Waiviogit/waivio/assets/67378322/da21aef2-738d-404b-a27e-1a40ad1504fa)

![image](https://github.com/Waiviogit/waivio/assets/67378322/e6a5ba28-1a8a-4eec-a9c8-1fb679bffe4a)

![image](https://github.com/Waiviogit/waivio/assets/67378322/dd4bab16-231f-403b-b6ad-ec4c9c9bfc76)

## Upload to Waivio
This functionality scans the Amazon URL, generates the required file, and immediately initiates the import to Waivio under the currently logged-in user.

![image](https://github.com/Waiviogit/waivio/assets/67378322/9e81c7a4-8156-4090-9b7d-16b5b3146f04)

![image](https://github.com/Waiviogit/waivio/assets/67378322/5174b90c-0437-4a5b-86f2-3fa9ccbee4f8)

![image](https://github.com/Waiviogit/waivio/assets/67378322/a1c1c947-777e-44cd-9bcd-2e3a24a2e0fa)

## Create review draft
This functionality creates a post based on a YouTube video using ChatGPT.
The user can publish the draft directly to Waivio by clicking the Publish button.

A progress bar indicates the status of post creation, particularly during video analysis.
Since video analysis starts automatically at the beginning of the post creation process, it includes both the analysis itself and a few interactions with AI to improve the text for display as a post. ![image](https://github.com/user-attachments/assets/497a56ff-99eb-454d-9286-1e5756f1345b)

![image](https://github.com/Waiviogit/waivio/assets/67378322/5f8bea80-400b-4c76-a8c7-ec077bae5d18)
![image](https://github.com/user-attachments/assets/497a56ff-99eb-454d-9286-1e5756f1345b)
![Image](https://github.com/user-attachments/assets/7771cc48-1286-443c-8d7a-40255b0891f9)
![image](https://github.com/Waiviogit/waivio/assets/67378322/0c8d2ef9-fe93-4600-bd21-cd654b41f27c)

## Google maps
It's also possible to download information about businesses and restaurants from Google Maps.
To accomplish this, users need to obtain a Google API key. Instructions on how to obtain this key are provided [here](https://www.waivio.com/object/jiw-google-maps-integration-set-up-an-api-key/page).
![image](https://github.com/Waiviogit/waivio/assets/67378322/2117ebeb-9f87-48e8-aaef-ac1984c6f38e)

There is a warning pop-up, if the selected type in the extension is different from the type of the object they want to upload. 

The system identifies this object as a restaurant, but it is currently set as a business. If you still wish to proceed with downloading it as a business, please click Ok.
![image](https://github.com/user-attachments/assets/2bb51639-8dcd-49f4-a5b1-98e3fe03dbe1)


## Show ID
There is a button to show the ID for objects on Google Maps and OpenStreetMap. The user can then get the ID from Google Maps and add it to previously added objects. After that, they can upload the desired object to ensure that duplicates are not created and new information is retrieved for the object.

After clicking the "Show Google ID" or "Show OSM ID" button, a modal window will appear with the type and ID value.

![image](https://github.com/user-attachments/assets/cfb34d2c-a924-4926-96f7-2ff93992a3e4)
![image](https://github.com/user-attachments/assets/c01f6da1-e9c2-43c1-a869-409b800ba5ce)


![image](https://github.com/user-attachments/assets/d3e33c37-70d0-4e53-803b-6508069f4800)
![image](https://github.com/user-attachments/assets/f7189b21-f680-41e2-a688-249b63280a71)


## Warning "Object already exists"
"Warn the user if the object already exists in Waivio, and provide an option to open it immediately. After clicking the extension button, a warning modal window will appear with a 'Go to Object' button.
![image](https://github.com/user-attachments/assets/4445928f-7c85-4467-b49c-6c81ad3c9ff5)

## Upload link object type
The user can upload a link object type. To do this, open a site, click on the extension, and then select either 'Create link object'. After clicking on the button, the 'import' of the link object to Waivio will begin, and a record will be added to the import table. Data will be extracted from the metadata, including the avatar, title, description, and link. The description can also be generated using ChatGPT.
- 'Create link object' means that the URL will represent the main site, and all subdirectories will be acceptable.


![image](https://github.com/user-attachments/assets/ec3416ff-24a6-4ab0-a3a0-9b462c4d363a)

## Create recipe draft
On YouTube, the user can see an option 'Create Recipe Draft' in the extension. This will generate a recipe draft using ChatGPT and the video's subtitles or description below the video. 

User can create a recipe object from the draft via Create object button. After creation the link will be added to the draft.
User can publish the draft directly to Waivio via Publish button.
A progress bar indicates the status of post creation, particularly during video analysis.
Since video analysis starts automatically at the beginning of the post creation process, it includes both the analysis itself and a few interactions with AI to improve the text for display as a post. 

![image](https://github.com/user-attachments/assets/497a56ff-99eb-454d-9286-1e5756f1345b)
![image](https://github.com/user-attachments/assets/3558f198-7228-4d49-9e08-c4cbf5b1e655)
![image](https://github.com/user-attachments/assets/be2ccfac-ae5a-4193-8b4d-1dc0487be4db)

Image can be attached (e.g., a screenshot) in the recipe draft modal window so that, when the recipe object is created, its avatar will be generated from this image instead of the default preview. And show default preview.

<img width="653" height="881" alt="Image" src="https://github.com/user-attachments/assets/7cf6f66e-4750-48bb-a5a4-bdb978eb27b7" />


Fixes for the creation post modal window:
* A video link will look like usual link [Watch video](https://...). 
* Calories and macros to recipe object. 
* The ability to drag. 
* Ensure that it does not close when clicking outside of it. 
* If an error occurs while creating the recipe object, do not disable the button. 
- Existing object check for "Create object" button in Recipe draft. 
<img width="514" height="196" alt="Image" src="https://github.com/user-attachments/assets/ccfd1121-294a-411a-9eba-203428a1be0a" />

The object creation modal window with the object link opens after clicking Create object in the Recipe draft.
<img width="533" height="165" alt="image" src="https://github.com/user-attachments/assets/c9c1a5a7-adab-44d1-a2ca-8ee7ea0fd359" />

## Supported platforms
The extension supports YouTube, YouTube Shorts, TikTok, Instagram, 3Speak, Waivio.
Buttons:
- Create post draft
- Create recipe draft
- Re-post
- Create * link

![image](https://github.com/user-attachments/assets/ba8fe6a7-1417-4a0f-a4b8-95d2acf37825)

## Video analysis using AI Gemini
A new 'Camera' button  is now available in the post creation modal window for the following options: "Create post draft", "Create recipe draft", "Re-post". 
We assume that initially, this button will be used for video analysis, followed by the Regenerate button to adjust the format. Different prompts will be used for each case — one for "Create post draft", based on the given scenario, and another for "Create recipe draft", tailored to the provided recipe.
![Image](https://github.com/user-attachments/assets/71273f2c-e089-4372-9e80-8b839f019724)

## Analyze with AI

Instead of the "Analyze with AI" button, three new buttons are available: Product, Business, and Person. Clicking any of these buttons opens a modal window with the corresponding object fields.

There is an intermediate AI step to separately ask whether information is available for the given page, place, or person, so that more information is included in the modal windows for Product, Business, and Person.

<img width="305" height="584" alt="Image" src="https://github.com/user-attachments/assets/d6edabd7-da5c-44d8-8d2a-0180a0055416" />

### Product modal window fields
Same as now.
Name
Avatar
Gallery
Brand
Manufacturer
Description
Price
Compare price
Price currency
Weight
Rating
Website
Group ID
Product IDs
Categories
Merchants
Features
Options
List permlinks

<img width="1124" height="5864" alt="image" src="https://github.com/user-attachments/assets/6034556f-8e09-45d5-8055-9ccaa00ddf04" />


### Business modal window fields
Name 
Avatar
Gallery item
Description
Address
Latitude
Longitude
Working hours
Website
Email
Price
Price currency
Company IDs
List permlinks


### Person modal window fields
Name 
Avatar
Gallery item
Description
Address
Latitude
Longitude
Working hours
Website
Email
Price
Price currency
Product IDs
List permlinks

* Product ID try to take from URL.
* Take only product options that connected to it, not all of them.
* Add to list field to add lists permlinks.

Working flow:
1. Take a screenshot (similar to creating a link object avatar).
1. Provide this image to AI for information extraction.
1. Display the extracted information in a modal window, allowing the user to edit the content (similar to when creating a post draft)

![image](https://github.com/user-attachments/assets/97dbfd3a-bdfa-4af7-a2e6-8262c0b0a642)

## Tutorial draft
A button for creating a tutorial post - Tutorial draft. It describes step-by-step instructions (Step 1, Step 2, etc.) with the names of specific products and include brand tags.

![image](https://github.com/user-attachments/assets/f27581fa-c911-4ccd-a5e2-a33d119b6938)
<img width="594" height="830" alt="image" src="https://github.com/user-attachments/assets/ba8112d6-413d-4162-97c9-35091f6b1561" />

## Comment view
In the modal window, there is a switch that toggles between post mode and comments mode. In comments mode, comments are smaller and cannot be published.
<img width="584" height="859" alt="image" src="https://github.com/user-attachments/assets/456fc2a9-ad12-4e1b-93c5-dfb45f3a9bf9" />



## Additional information:
- "Upload to Waivio" has language recognition for different Amazon domains. For example, products imported directly to Waivio via https://amazon.pl will have locale "pl". [#5451](https://github.com/Waiviogit/waivio/issues/5451)
- Display the necessary buttons for a specific resource: for YouTube - "Create post draft", for Amazon - others, for different sources - "No actions available". [#5445](https://github.com/Waiviogit/waivio/issues/5445)
- "Create post draft" has custom modal window similar to Wavio style with Copy button. [#5441](https://github.com/Waiviogit/waivio/issues/5441) [#5422](https://github.com/Waiviogit/waivio/issues/5422)
- [extension / path] if you open a product on amazon from a search, then the path is not shown, however, if the same product is opened via the link .../dp/[ASIN], then the optimal path is shown and can be used to form departments. So the extension just needs to be able to read the path, and the correct screen is the data admin's concern. [#5307](https://github.com/Waiviogit/waivio/issues/5307)
- Added datafinity call and look for records for walmart, target for product ID (from our account), to "Upload to Waivio"
- Buttons are blocked until the page is fully loaded.[extension / AI] Fix currency accuracy for "Analyze with AI"
#7564

- [extension / description] on some products the description is hidden under the About button. It looks like extension doesn't find it in these cases. [#5479](https://github.com/Waiviogit/waivio/issues/5479)
- [extension / menu] small changes in button names. It's also good to add the version number at the bottom so you can easily figure out if you should do an upgrade [#5413](https://github.com/Waiviogit/waivio/issues/5413)
- Extension: Remove "department" field from required [#5572](https://github.com/Waiviogit/waivio/issues/5572)
- Add product export from Sephora to waivio product extension [#5862](https://github.com/Waiviogit/waivio/issues/5862)
- Add product export from Walmart to waivio product extension [#5877](https://github.com/Waiviogit/waivio/issues/5877)
- skuId from sephora should be written in the features instead of the product id [#5930](https://github.com/Waiviogit/waivio/issues/5930)
- [extension / sephora] Apparently, the product Id can be simplified, it makes sense to save the SKU number as a separate Product ID (search for other IDs using it in Datafiniti), and also add a buy it on “Sephora” button [#5909](https://github.com/Waiviogit/waivio/issues/5909)
- extension / walmart] The product ID is currently complex, but it can be simplified to a product number (there is a chance that Datafiniti can find the product using it and recover the Amazon ASIN too) [#5908](https://github.com/Waiviogit/waivio/issues/5908)
- [extension / books] When importing books, Group ID is missing and different options are not combined [#6191](https://github.com/Waiviogit/waivio/issues/6191)
- Take one asin kindle as group id for importing books via extension [#6236](https://github.com/Waiviogit/waivio/issues/6236)
- adaptation /gp/ amazon link mark: [extension / reload] On some Amazon URLs, the message telling you to change the URL format does not cause the page to reload (the message is slightly different). In theory, this URL does not need to be reloaded - this format appears when a person selects products from his Amazon Wishlist. [#6181](https://github.com/Waiviogit/waivio/issues/6181)
- Add import Publication date, Language, ‏ Print length fields for book via extension [#6251](https://github.com/Waiviogit/waivio/issues/6251)
- [extension / in-stock] I would like not to import options related to product availability - this changes too often [#6255](https://github.com/Waiviogit/waivio/issues/6255)
- [extension / business] when forming an address line, the house number comes before the street name (1), you also need to read the name of the province (2), plus the postal code [#6383](https://github.com/Waiviogit/waivio/issues/6383)
- [extension / chatGPT] another option for reading business information using AI [#6275](https://github.com/Waiviogit/waivio/issues/6275)
- Move dropdown to before buttons on extension [#6425](https://github.com/Waiviogit/waivio/issues/6425)
- Add guest information to cookies [#6451](https://github.com/Waiviogit/waivio/issues/6451)
- [HiveAuth / extension] The user is not determined when using an extension if it is registered via HiveAuth (HiveSigner works fine). The text of the message can be changed [#6382](https://github.com/Waiviogit/waivio/issues/6382)
- [extension / text] fix the text on Where to find your API key [#6455](https://github.com/Waiviogit/waivio/issues/6455)
- Fix ChatGPT prompt for business, not use Nestled [#6516](https://github.com/Waiviogit/waivio/issues/6516)
- [extension / business] Improve business description prompt for ChatGPT using user reviews [#6478](https://github.com/Waiviogit/waivio/issues/6478)
- [Extension / GMaps] upload businesses to the Hive blockchain directly from Google Maps [#6229](https://github.com/Waiviogit/waivio/issues/6229)
- [extension / google map] The extension should be compatible with all Google domains hosting Google Maps [#6495](https://github.com/Waiviogit/waivio/issues/6495)
- [extension / guest] 1. error when importing goods/businesses through a guest account 2. Change the message to "The Waivio authorization token is invalid." to understand what exactly the token is. [#6529](https://github.com/Waiviogit/waivio/issues/6529)
- [extension / openstreetmap] add show id button for openstreetmap [#6717](https://github.com/Waiviogit/waivio/issues/6717)
- [extension / google map] add a 'Show Google ID' button and a modal window to display the ID in extension for Google Maps. [#6704](https://github.com/Waiviogit/waivio/issues/6704)
- [extension / message] change the message text to account for the type of imported object [#6714](https://github.com/Waiviogit/waivio/issues/6714)
- [extension / warning] Warn the user if the object already exists in Waivio, and provide an option to open it right away. [6867](https://github.com/Waiviogit/waivio/issues/6867)
- [extension / link object] Upload link object via extension [#6866](https://github.com/Waiviogit/waivio/issues/6866)
- [extension / youtube] Add options to create recipe draft [#6758](https://github.com/Waiviogit/waivio/issues/6758)
- [extension / YT shorts] add support for Y.T. Shorts (reviews, recipes) [#7082](https://github.com/Waiviogit/waivio/issues/7082)
- [extension / no transcript] some videos have descriptions but no transcript (captions). It shows an error now, but you could actually try creating a post. [#7260](https://github.com/Waiviogit/waivio/issues/7260)
- [extension / instagram] set up generation of recipes, re-posts, etc. and for Instagram posts [#7248](https://github.com/Waiviogit/waivio/issues/7248)
- [extension / fixes] Extension fixes: 1. Add the buttons "Create Draft" and "Create Recipe Draft" for TikTok. 2. Remove the exact link creation button. 3. Rename "Create Post" to "Re-post". [#7255](https://github.com/Waiviogit/waivio/issues/7255)
- [extension / recipe] bring the draft as close as possible to the desired result, remove the link to chatGPT since here it improves, and does not generate content (negativity from readers). [#7249](https://github.com/Waiviogit/waivio/issues/7249)
- [extension / AliExpress] Add a product scraping via extension from AliExpress. [#7246](https://github.com/Waiviogit/waivio/issues/7246)
- [extension / TikTok] there is no "Create object" button on TikTok (and Instagram) recipes yet [#7258](https://github.com/Waiviogit/waivio/issues/7258)
- [extension / recipe] Add ability to create recipe object in "Create recipe draft" option. [#7239](https://github.com/Waiviogit/waivio/issues/7239)
- [extension / publish] Add the ability to publish posts via the extension from "Create post draft" and "Create recipe draft". [#7189](https://github.com/Waiviogit/waivio/issues/7189)
- [extension / recipe] generated recipe (extension v 1.6.1) does not match the original (YT Shorts description) [#7228](https://github.com/Waiviogit/waivio/issues/7228)
- [extension / recipe] Add emojis at the beginning of the ingredient list generated in post by ChatGPT via the extension. [#7240](https://github.com/Waiviogit/waivio/issues/7240)
- [extension / publish] Add the ability to publish posts directly from extension on Waivio. (Re-post) [#7091](https://github.com/Waiviogit/waivio/issues/7091)
- Fix creation of link object via extension: remove "*" [#7348](https://github.com/Waiviogit/waivio/issues/7348)
- [extension / recipes] improve recipe formatting. Currently, guides have to spend time [extension / website] Add a website field when importing from the extension to record the original site for 'Analyze with AI'
#7562on manual formatting. There is even a ChatGPT script for this. [#7327](https://github.com/Waiviogit/waivio/issues/7327)
- [extension / video] Add video analysis using AI Gemini [#7403](https://github.com/Waiviogit/waivio/issues/7403)
- [extension / regenerate] recipes sometimes have little information. We need to add a feature to be able to regenerate a recipe based on additional information manually added by the user. [#7365](https://github.com/Waiviogit/waivio/issues/7365)
- Fix chrome extension description [#7312](https://github.com/Waiviogit/waivio/issues/7312)
- [posts / extension ] "Posted by guest" text will be broken after editing a post. [#7323](https://github.com/Waiviogit/waivio/issues/7323)
- [extension / regenerate] When regenerating recipes, you need to include the original information from the video so that you can simply add additional information to the window for integration into the recipe. [#7390](https://github.com/Waiviogit/waivio/issues/7390)
- [extension / AI] Extensions fixes for Analyze with AI [#7536](https://github.com/Waiviogit/waivio/issues/7536)
- [extension / recipe] Extension fixes while generating a recipe draft. [#7383](https://github.com/Waiviogit/waivio/issues/7383)
- [extension / ai] Add a new experimental button "Edit with AI" for importing objects from different sources using AI (Temu, Instacart etc.). [#7495](https://github.com/Waiviogit/waivio/issues/7495)
- [extension / recipes] the recipes editing window needs to allow copying information from the background, like it works in Edit with AI [#7526](https://github.com/Waiviogit/waivio/issues/7526)
- [extension / ai] Implement a universal way to add images to modal windows from different sources for "Analyze with AI" extension feature. [#7561](https://github.com/Waiviogit/waivio/issues/7561)
- [extension / website] Add a website field when importing from the extension to record the original site for 'Analyze with AI' [#7562](https://github.com/Waiviogit/waivio/issues/7562)
- [extension / Product ID] In Analyze with AI mode, the entire URL is entered in the Product ID field. It will be difficult to make a Buy Now link from this later. ChatGPT handled the task well. [#7558](https://github.com/Waiviogit/waivio/issues/7558)
- [extension / AI] Fix currency accuracy for "Analyze with AI" [#7564](https://github.com/Waiviogit/waivio/issues/7564)
- [extension / progress] Add a progress bar or visual indicator to show the status of post creation, especially during video analysis, to clarify whether the process is still ongoing or if an error has occurred. [#7677](https://github.com/Waiviogit/waivio/issues/7677)
- [extension / tutorial] Add a new tutorial draft button [#7672](https://github.com/Waiviogit/waivio/issues/7672)
- [extension / recipe] Add existing object check for "Create object" button in Recipe draft. [#7674](https://github.com/Waiviogit/waivio/issues/7674)
- [extension / tutorial] In addition to the sequence of steps, the key task of the tutorial is to recognize the brands of all the products that appear on the screen. [#7686](https://github.com/Waiviogit/waivio/issues/7686)
- [extension / recipe] There is no description in this video and in addition to the list of ingredients, AI should offer its own version of proportions. Now it often says "as needed", "to taste". [#7634](https://github.com/Waiviogit/waivio/issues/7634)
- [extension / recipes] the recipe is given in the description, but in our version there are many differences [#7627](https://github.com/Waiviogit/waivio/issues/7627)
- [extension / video] Add author information and ask the bot to be specific as possible regarding listed brands, places, and people. [#7624](https://github.com/Waiviogit/waivio/issues/7624)
- [extension / video] By default, when generating the first post or recipe draft, we should also include video analysis. [#7490](https://github.com/Waiviogit/waivio/issues/7490)
- [extension / recipes] in two different projects, on different recipes, the same Product ID was obtained and the second recipe began to be written over the existing one. Perhaps, Product ID can be made based on video URL. [#7480](https://github.com/Waiviogit/waivio/issues/7480)
- [extension / channel] The tags list should include the channel name (reposts, drafts, recipes, links, etc.). This hashtag will then be easy to use for selections or filtering within the blog. [#7269](https://github.com/Waiviogit/waivio/issues/7269)
- [extension / brand] The increased focus on recognizing product brands in videos sometimes has the side effect of causing phrases like "no specific brand specified", "no brand mentioned", etc. to appear in the final draft when the brand is not found. [#7773](https://github.com/Waiviogit/waivio/issues/7773)
- [extension / recipe] Move the plus button to the same place as the preview. [#7793](https://github.com/Waiviogit/waivio/issues/7793)
- [extension / recipes] you can't add a space in the title. Other letters work, you can even paste the space character, but pressing the space works as start/stop for the video [#7828](https://github.com/Waiviogit/waivio/issues/7828)
- [extension / 3speak] when generating a recipe, the interface gets stuck at the "Analyzing content with AI" stage [#7831](https://github.com/Waiviogit/waivio/issues/7831)
- [extension / analyze] I can't run page analysis on this store [#7816](https://github.com/Waiviogit/waivio/issues/7816)
- [extension / waivio] Add support for Waivio posts to enable extension usage. [#7824](https://github.com/Waiviogit/waivio/issues/7824)
- [extension / publish] If you click Publish during recipe generation, a warning is displayed. But if you click Ok on it, the entire generation process is interrupted. [#7830](https://github.com/Waiviogit/waivio/issues/7830)
- [extension / analyze] on the Shopify store page very little information gets into the product analysis results [#7770](https://github.com/Waiviogit/waivio/issues/7770)
- [extension / recipe] Add the ability to attach an image (e.g., a screenshot) in the recipe draft modal window so that, when the recipe object is created, its avatar will be generated from this image instead of the default preview. [#7774](https://github.com/Waiviogit/waivio/issues/7774)
- [extension / review] Rename and fix Post draft: Rename to "Review draft". Fix prompt: the review should be in a meaningful format, include the author name, a summary of the text, and be written in the third person [#7775](https://github.com/Waiviogit/waivio/issues/7775)
- [extension / video] The video is not always included in the tutorial text.[#7778](https://github.com/Waiviogit/waivio/issues/7778)
- [extension / youtube] there is an error processing links generated by ChatGPT on YT videos [#7779](https://github.com/Waiviogit/waivio/issues/7779)
- [extension / image] with Data Import we can create an avatar from the description. But in the extension we could probably create an avatar based on the video. Gemini API does not yet (?) allow creating pictures from videos. [#7739](https://github.com/Waiviogit/waivio/issues/7739)
- [extension / ai] Extension fixes: Keep only one step (no need in post format) for video analysis in the Create Post draft. Add people, locations, and products to video analysis in the Create Post draft. Add "Compare Price" to the Analyze with AI modal window. [#7602](https://github.com/Waiviogit/waivio/issues/7602)
- [extension / review] Fix the prompt for the review draft. It's too formal and needs to sound more natural and human. [#7806](https://github.com/Waiviogit/waivio/issues/7806)
- [extension / avatar] When importing all these products using Analyze With AI, the avatars and galleries were manually selected correctly, however, after importing, the avatars on the products turned out to be different. [#7596](https://github.com/Waiviogit/waivio/issues/7596)
- [extension / aliexpress] Add information from specifications block to import [#7275](https://github.com/Waiviogit/waivio/issues/7275)
- [extension / buttons] Fix button names: Remove the word “Create” from the button names (for draft, recipe, and link). [#7671](https://github.com/Waiviogit/waivio/issues/7671)
- [extensions / recipe] Fix the prompt for the recipe: when analyzing the video, all ingredients and equipment shown should be identified. Specifically, determine the brand. [#7685](https://github.com/Waiviogit/waivio/issues/7685)
- extension / Instagram] when generating a specific recipe, the video loading phase flies by quickly, the recipe does not match the video (1). When trying to re-analyze (2), an error occurs. [#7705](https://github.com/Waiviogit/waivio/issues/7705)
- [extension / tutorial] on the same video the results on YouTube are OK, but on Instagram - in the third person (not a tutorial, but a story about the video). Also the Re-generate button freezes (I tried to add instructions). [#7702](https://github.com/Waiviogit/waivio/issues/7702)
- [import / recipe] On the recipe re-import, if some fields were rejected, new updates should be generated for them. [#7794](https://github.com/Waiviogit/waivio/issues/7794)
- [extension / copy link] After Creatу Object (Recipe) there is a confirmation screen. On it you need the Copy Link button to throw a link to the specified object into the Clipboard (so that later it can be easily added to the list on the site). [#7790](https://github.com/Waiviogit/waivio/issues/7790)
- [extension / amazon] When there are discounts on Amazon, they can now be imported correctly so that after Data Import they show up as they do on Amazon itself. [#7815](https://github.com/Waiviogit/waivio/issues/7815)
- [extension / analyze] in the product options allow adding images. Ideally, it would be good to insert the avatar of the product itself into the first option, but at this point we don't have a waivio URL for it yet. [#7792](https://github.com/Waiviogit/waivio/issues/7792)
- [extension / copy] when creating an object on the confirmation screen there is a Copy button and it works, but some animation is needed on the button to make it clear that copying has occurred. [#7829](https://github.com/Waiviogit/waivio/issues/7829)
- [extension / 3speak] If a post contains a pasted video link and the exact upload date is unavailable, so we cannot perform video analysis. In this case, an error pop-up should inform the user that video analysis is not available. [#7836](https://github.com/Waiviogit/waivio/issues/7836)
- Extension fixes: Added a button to minimize the window, making it easier to rewind or fast-forward videos. Fixed an issue where the "Create object" button could get stuck when clicking on several videos in a row (around 5 or more). [#7844](https://github.com/Waiviogit/waivio/issues/7844)
- [extension / recipe] Pull the first image from the post to use as the default avatar for the recipe object when creating a recipe draft on Waivio. [#7838](https://github.com/Waiviogit/waivio/issues/7838)
- [extension / analyze] It would be good to add the Add to list field to the Add Product dialog (analyze with AI): so that after creating an object, it would be immediately added to the specified list. [#7846](https://github.com/Waiviogit/waivio/issues/7846)
- Increase the video upload size from 50 MB to 100 MB. [#7847](https://github.com/Waiviogit/waivio/issues/7847)
- [extension / TikTok] Video analysis stopped working. The uploaded URL was blocked. [#7876](https://github.com/Waiviogit/waivio/issues/7876)
- [extension / social] Add support for social sites to enable extension usage. [#7835](https://github.com/Waiviogit/waivio/issues/7835)
- [extension / page] In the extension, pressing the spacebar still starts/stops the video on the main page [#7879](https://github.com/Waiviogit/waivio/issues/7879)
- [data import / avatars] Sometimes text appears in generated avatars. You need to add the "no text" instruction to the image generation request. [#7881](https://github.com/Waiviogit/waivio/issues/7881)
- [extension / import] when creating a recipe, in 10-15% of cases, there is a failure in Data Import. The recipe is created, the post is published, but the information about the recipe still does not appear. You have to re-import. [#7832](https://github.com/Waiviogit/waivio/issues/7832)
- [extension / analyze] It would be good to add the Add to list field to the Add Product dialog (analyze with AI): so that after creating an object, it would be immediately added to the specified list. [#7846](https://github.com/Waiviogit/waivio/issues/7846)
- [extension / product ID] Improve the product ID for recipes if the object is created using an extension on Waivio, social sites, or Preakd. The unique ID should be based on the post permalink without the site domain to prevent object duplication. [#7940](https://github.com/Waiviogit/waivio/issues/7940)
- [extension / text] The app prepares formatted posts in markup. However, in addition to preparing posts, it also handles preparing comments (a simple format, see HiveCooking comments on YouTube). Manually formatting them takes a long time. [#7928](https://github.com/Waiviogit/waivio/issues/7928)
- [extension / youtube] "Failed to fetch" errors have been frequently occurring when downloading recipes from YouTube. [#7883](https://github.com/Waiviogit/waivio/issues/7883)  [#7941](https://github.com/Waiviogit/waivio/issues/7941)
- [extension / duplicates] The recipe was created using Extension, but Data Import didn't work the first time. When I ran Create Recipe again, a second object with the same ProductID was created. [#7902](https://github.com/Waiviogit/waivio/issues/7902)
- [recipes / tags] Currently, the quality of tags on recipes is low, and recipes are filtered by them in profiles and on simple websites.
[#8006](https://github.com/Waiviogit/waivio/issues/8006)
- [extension / comment] Markup artifacts sometimes remain. It would also be a good idea to disable the Publish button in comment mode to prevent the post from being published without a video. [#7942](https://github.com/Waiviogit/waivio/issues/7942)
- [extension / comments] Remove the introduction paragraph from the comment. You should start with the ingredients right away. [#7945](https://github.com/Waiviogit/waivio/issues/7945)
- [data import / avatars] When importing recipes, the avatars do not match the specified images (the first case is a pasted screenshot, the second is taken automatically from the video) [#7944](https://github.com/Waiviogit/waivio/issues/7944)
- [extension / avatar] 1.8.3 supports social.gifts sites for generating recipes, but 1) the image for the avatar stopped loading automatically in the interface 2) the result does not match the specified avatar prototype [#7925](https://github.com/Waiviogit/waivio/issues/7925)
- [extension / data import] Of the three recipes, one failed to load. The object was created (A), the post was published (B), but the data import (C) never started (the Data Import table only shows objects 2 and 3). [#7943](https://github.com/Waiviogit/waivio/issues/7943)
- [extension / comment] Add a restriction on comment text length. [#7972](https://github.com/Waiviogit/waivio/issues/7972)
- [extension / tiktok] I can't process TikTok recipes. The error occurs even on short videos. [#8165](https://github.com/Waiviogit/waivio/issues/8165)
- [extension / comment] The comment generated by the extension is too long to be published on Instagram. [#8121](https://github.com/Waiviogit/waivio/issues/8121)
- [recipes / avatars] New avatars are low-resolution (blurry), but manually generated images produce significantly better quality. Even older avatars look better. [#8050](https://github.com/Waiviogit/waivio/issues/8050)
- [extension / analyze with AI] Separate Analyze with AI into three options: Product, Business, and Person. [#8063](https://github.com/Waiviogit/waivio/issues/8063)
- [extension / ai] Add an intermediate AI step to separately ask whether information is available for the given page, place, or person, so that more information is included in the modal windows for Product, Business, and Person. [#8199](https://github.com/Waiviogit/waivio/issues/8199)
- [extension / instagram] When editing Instagram videos, it would be a good idea to include a warning that the video cannot be played on third-party sites (similar to other social platforms) [#8181](https://github.com/Waiviogit/waivio/issues/8181) - NO SOLUTION
- [extension / recipe] The recipe generated from the post on Waivio is not accurate. [#8174](https://github.com/Waiviogit/waivio/issues/8174)
- [extension / ai] Add Product, Business, and Person buttons for YouTube, Instagram, and TikTok. [#8198](https://github.com/Waiviogit/waivio/issues/8198)
- [extension / person] Add social links field for Person, Business. [#8200](https://github.com/Waiviogit/waivio/issues/8200)
- [extension / analyze] The app can't read the name, address, photos, etc. from Distriator. [#8142](https://github.com/Waiviogit/waivio/issues/8142)
- [extension / youtube] Add a pop-up message to inform the user that this YouTube video is restricted from being displayed on external platforms. Show this pop-up before generating the post with AI. [#8120](https://github.com/Waiviogit/waivio/issues/8120)
- [extension / recipe] On a specific video, recipe generation does not start (the button in the extension does not click). [#8054](https://github.com/Waiviogit/waivio/issues/8054)
- [extension / person] If the price is zero, then it does not need to be imported (we give it visual priority in cards and on the page) [#8219](https://github.com/Waiviogit/waivio/issues/8219)
- [extension / person] In the import confirmation window, you need to click the Copy button to immediately get a link to the object (as with recipes) [#8218](https://github.com/Waiviogit/waivio/issues/8218)