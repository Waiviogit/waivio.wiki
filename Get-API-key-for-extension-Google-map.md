Got to Google Cloud Platform https://cloud.google.com/
Sign in with your Google account.
Click on Console link in header 
![image](https://github.com/Waiviogit/waivio/assets/67378322/a8f7caa0-08a3-40a8-aede-c38e399d99f0)

Create a New Project: If you don't have an existing project, create a new one by clicking on the "Select a project" dropdown menu at the top of the page, then click on "New Project". Follow the prompts to create your project, giving it a name and selecting the organization if necessary.
![image](https://github.com/Waiviogit/waivio/assets/67378322/da41dbf5-92b8-46f7-8724-fe3279a9bd45)
![image](https://github.com/Waiviogit/waivio/assets/67378322/7e9e4a96-8623-4ae9-9235-87d749b74ddb)
![image](https://github.com/Waiviogit/waivio/assets/67378322/d5e2645f-a84e-40ca-8dca-2526135c9014)
![image](https://github.com/Waiviogit/waivio/assets/67378322/581a41ee-ce01-4d9c-973e-20b9b12212b2)





Enable Billing: Before you can use Google Cloud services, you need to enable billing for your project. To do this, click on the "Navigation menu" (the three horizontal lines) in the upper-left corner of the Cloud Console, then navigate to "Billing" and select "Billing" from the dropdown menu. Follow the instructions to set up billing for your project.
![image](https://github.com/Waiviogit/waivio/assets/67378322/36b549ca-5f24-443c-9aab-e5d3ef75a403)
![image](https://github.com/Waiviogit/waivio/assets/67378322/056877e1-52d1-4073-b314-48f6d0d656ca)
![image](https://github.com/Waiviogit/waivio/assets/67378322/0621fa96-22e4-43c7-91f2-93450016a527)
![image](https://github.com/Waiviogit/waivio/assets/67378322/a620675e-e5e0-4a08-a025-56addf80b79f)
![image](https://github.com/Waiviogit/waivio/assets/67378322/11f062cf-e683-4af2-98a3-05d05fc51647)






Navigate to the API & Services Dashboard: Once billing is enabled, navigate back to the Cloud Console dashboard by clicking on the Google Cloud Platform logo in the upper-left corner. Then, click on the "Navigation menu" again, and under "APIs & Services", select "Dashboard".
![image](https://github.com/Waiviogit/waivio/assets/67378322/c7bb22ff-13c8-48d5-9325-45b250e86998)
![image](https://github.com/Waiviogit/waivio/assets/67378322/abc229e0-b8c5-4167-b25e-8c517a0c62b5)
![image](https://github.com/Waiviogit/waivio/assets/67378322/95ef66c3-2e7c-4393-b142-f118366a2f77)




Enable the API: In the API & Services Dashboard, click on the "+ Enable APIs and Services" button. In the search bar, type the name of the API you want to use (e.g., "Places API"). Select the API from the list of results, then click on the "Enable" button to enable it for your project.
![image](https://github.com/Waiviogit/waivio/assets/67378322/c512146a-ac2c-4c43-8485-c9a3a6a942f4)
![image](https://github.com/Waiviogit/waivio/assets/67378322/990ec307-f7da-4a43-bd62-99bafe378e73)
![image](https://github.com/Waiviogit/waivio/assets/67378322/35218d83-1e29-4056-bff0-e5568b7a7d29)
![image](https://github.com/Waiviogit/waivio/assets/67378322/e0d15925-80e4-4eb7-a9c5-782653e7768b)





Create API Key: After enabling the API, click on the "Credentials" tab in the left sidebar. Then, click on the "+ Create credentials" button and select "API key" from the dropdown menu.
![image](https://github.com/Waiviogit/waivio/assets/67378322/461ce471-24e7-4638-bf41-57877fe6e303)
![image](https://github.com/Waiviogit/waivio/assets/67378322/6f3fff38-3c8f-4b8e-b847-c2a572abf920)
![image](https://github.com/Waiviogit/waivio/assets/67378322/e570abf8-bc2f-487a-b678-68517b965921)




Restrict API Key (Optional): For security purposes, you may want to restrict the usage of your API key. You can do this by clicking on the "Restrict Key" button after creating your API key. Here, you can set restrictions based on IP addresses, referrers, or APIs.

Copy the API Key: Once your API key is created, it will be displayed on the screen. Copy the API key to your clipboard. Be careful not to share it publicly, as it can be used to access your Google Cloud services and may incur charges if misused.

![image](https://github.com/Waiviogit/waivio/assets/67378322/44224738-669f-462a-b71e-282d26e7d0c5)
![image](https://github.com/Waiviogit/waivio/assets/67378322/d4c45f24-449c-42c3-9bde-8d040cba477d)


________________
To import items from Google Maps into Waivio, you'll need a Google API key for the Waivio Chrome extension. Below are step-by-step instructions on how to obtain and configure your Google API key.
1. Sign in
- Go to the Google Cloud Platform website: https://cloud.google.com/.
- Sign in using your Google account.
- Click on the "Console" link in the header.





2. Create a project
- If you don't have an existing project, create a new one by clicking on the "Select a project" dropdown menu at the top of the page 





- Click on "New Project" 





- Follow the prompts to create your project, name it, and select the organization if necessary. 





3. Enable Billing
Before using Google Cloud services, you need to enable billing for your project.
- Go to the created project dashboard (via notification or dropdown menu). 



- Navigate to "Billing".



(Depends on which interface will be opened)





- Follow the instructions to set up billing for your project. 
(Note: Sometimes it can take up to 48 hours for Google to approve your billing method, you will see the corresponding text). 















4. Enable Places API
- Once billing is enabled, navigate back to the Cloud Console dashboard.
- Navigate to "APIs & Services". 



- Navigate to the "Library" page in the left sidebar.



- Find and click on "Places API". 



- Click "Enable".





5. Check and enable a new version too
(If you don't see the list with available apps)
- Go to the main dashboard.
- Navigate to "APIs & Services".
- Find "Place API" (optional step if you encounter a table like that).



- Find "Places API".
- Check that the Places API has the "Disable" text on the button; meaning it is active and enabled now. 
- Find the new version of "Places API (New)". 





6. Create API Key
- After enabling the API, click on the "Keys and Credentials" tab in the left sidebar.
- Click "Create credentials". 
- Choose "API key".



- The API key is now created, and you can copy it. 





7. Key usage
- Update your Waivio extension.
- Go to Google Maps.
- Choose an item on the map.
- Open the extension.
- Paste the key into the input field.
- Click "Set API key".






