When managing your website's domain settings, it's common to want a cohesive user experience by redirecting the www subdomain to your apex domain. Setting this up correctly via Cloudflare ensures that visitors access your site seamlessly, regardless of the URL they enter. This guide will walk you through the two fundamental steps to properly configure the www-to-apex redirection:

I. Setting Up or Modifying the DNS Record
1. Log in to the Cloudflare dashboard.
2. Select your domain.
3. Navigate to the DNS section and then the Records page.
4. Look for a record with the name "www".

![image](https://github.com/Waiviogit/waivio/assets/67378322/9c27b7a7-0721-400f-93ce-20ce356ef735)
 

5. If a "www" record exists:
    5.1. Click Edit.

    5.2. Decide if you're basing the record on IPv4 or IPv6. Either will work.

    5.3. Choose the type:

    "A" and enter "192.0.2.1" in the "IPv4 address" field (for IPv4)

    OR

    "AAAA" and enter "100::" in the "IPv6 address" field (both options are functional, so choose based on your preference or needs).

    5.4. Ensure the name remains as "www".

    5.5. Click Save.

![image](https://github.com/Waiviogit/waivio/assets/67378322/206e9c73-ae5f-4618-8edb-49af0c8da2a9)
 

6. If a "www" record does not exist:
    6.1. Click "Add record".

![image](https://github.com/Waiviogit/waivio/assets/67378322/1172c27b-2f13-436a-9b5d-26a980929a01) 

    6.2. Choose the type:

     "A" and enter "192.0.2.1" in the "IPv4 address" field (for IPv4)

    OR

    "AAAA" and enter "100::" in the "IPv6 address" field

    (Both options are functional, so choose based on your preference or needs).

    6.3. Set the name to "www".

    6.4. Click Save.

![image](https://github.com/Waiviogit/waivio/assets/67378322/bda5c932-10b1-4e21-bf90-89a6fa2a60b7) 

 

II. Configuring Redirection Using Bulk Redirects
1. Exit the domain configuration.
2. Access the main dashboard.
3. Navigate to Bulk Redirects.
4. Click on "Create Bulk Redirects List".

![image](https://github.com/Waiviogit/waivio/assets/67378322/f57c1c06-13c9-4cd7-a9da-f0ae8c20727e) 

5. Provide a name for the list and click "Next".

![image](https://github.com/Waiviogit/waivio/assets/67378322/576e7580-42c6-4796-af1d-ca32ec640752)
 

6. Select "Or, manually add URL redirects".
7. For the Source URL, enter your full domain with the "www" (e.g., [www.example.com](http://www.example.com/)).
8. For the Target URL, input the original domain, including "https://", and without "www" (e.g., https://example.com/).
9. Click "Next".

![image](https://github.com/Waiviogit/waivio/assets/67378322/e080f869-441d-4597-8dab-804bdf5af066)
 

10. Choose "Edit parameters".
11. Activate the following checkboxes:

    - Preserve query string

    - Subpath matching

    - Preserve path suffix

![image](https://github.com/Waiviogit/waivio/assets/67378322/f28898a2-abae-4c3c-9e9e-b8d32b77c86b)
 

12. Proceed by clicking "Next".
13. Click on "Continue to Redirect Rules".

![image](https://github.com/Waiviogit/waivio/assets/67378322/a18f564f-7d1d-4ba2-ab9f-0adf2fc59e34)
 

14. Provide a rule name.

15. Click "Save and Deploy".

![image](https://github.com/Waiviogit/waivio/assets/67378322/86db8c6b-43bf-4781-831f-b2bc398a50d9)
 

Now, when you enter your domain with "www", it should redirect to the main domain.

For more detailed information and potential troubleshooting, you can refer to the original documentation from Cloudflare https://developers.cloudflare.com/pages/how-to/www-redirect/.