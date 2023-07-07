The **Waivio Chrome Extension** is a browser extension designed to efficiently scrape Amazon pages and extract crucial information tailored to Waivio's requirements. Currently working for Chrome and Brave browsers.

Location: Tools -> Data management -> Chrome extension.

Text: 
```
Chrome extension
The Waivio Chrome Extension is a browser extension designed to efficiently scrape Amazon pages and extract crucial 
information tailored to Waivio's requirements. By effortlessly parsing through a product page, this extension gathers 
relevant data such as product names, prices, avatars, and more. After processing the collected information, it generates a 
compatible output file.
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
Extension features:
Create JSON: users can receive a .json file containing the Amazon page information.
Create XLSX: users can download an .xlsx file in a tabular format.
Copy to clipboard: page information can be copied to the clipboard for easy insertion into Google Sheets. This option copies the data without field names.
Scan for ASINs: tool can scan any Amazon URL and extract ASIN numbers of products from that webpage. It generates a search query for Datafiniti's product search API tab, downloads the file, and also instantly copies the information to the clipboard.
Upload to Waivio: tool scans the Amazon URL, generates the required file, and immediately initiates the import to Waivio under the currently logged-in user.
Create post draft: tool can create a post based on a YouTube video using chat GPT.
```
```
Link information:
Please note that in order for the extension to work correctly, the Amazon page link should look as follows: https://www.amazon.com/dp/ASIN_NUMBER

Here, amazon.com can be replaced with any Amazon regional site as well.
All unnecessary information must be removed manually from the link.
Examples:
https://www.amazon.pl/dp/B01LYYIMIO
https://www.amazon.com/dp/B0BPSNYSDC
```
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

Additional information:
- "Upload to Waivio" has language recognition for different Amazon domains. For example, products imported directly to Waivio via https://amazon.pl will have locale "pl". [#5451](https://github.com/Waiviogit/waivio/issues/5451)
- Display the necessary buttons for a specific resource: for YouTube - "Create post draft", for Amazon - others, for different sources - "No actions available". [#5445](https://github.com/Waiviogit/waivio/issues/5445)
- "Create post draft" has custom modal window similar to Wavio style with Copy button. [#5441](https://github.com/Waiviogit/waivio/issues/5441) [#5422](https://github.com/Waiviogit/waivio/issues/5422)
- [extension / path] if you open a product on amazon from a search, then the path is not shown, however, if the same product is opened via the link .../dp/[ASIN], then the optimal path is shown and can be used to form departments. So the extension just needs to be able to read the path, and the correct screen is the data admin's concern. [#5307](https://github.com/Waiviogit/waivio/issues/5307)
- Added datafinity call and look for records for walmart, target for product ID (from our account), to "Upload to Waivio"
- Buttons are blocked until the page is fully loaded.
- [extension / description] on some products the description is hidden under the About button. It looks like extension doesn't find it in these cases. [#5479](https://github.com/Waiviogit/waivio/issues/5479)