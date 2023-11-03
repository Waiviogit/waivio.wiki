If you encounter difficulties or issues with HTTPS for custom domains, you must configure a secure connection setting via Cloudflare. Follow these three steps to ensure HTTPS is set up correctly:

1. Activate the "Always use HTTPS" toggle:
* Open Cloudflare.
* Select your desired domain.
* Click on "SSL/TLS."
* Navigate to "Edge Certificates"
* Scroll down to the "Always Use HTTPS" section.
* Toggle to activate.

![image](https://github.com/Waiviogit/waivio/assets/67378322/b57bb898-99bf-47c2-9261-a57b83c976dd)
 

 

2. Checking the Encryption Mode:
* Navigate to the "Overview" in the "SSL/TLS" section.
* Ensure that your SSL/TLS encryption mode is set to either "Flexible" or "Full".

![image](https://github.com/Waiviogit/waivio/assets/67378322/a71d941c-71d2-4277-811b-9b77d4a779a3)
 

 

3. Reviewing additional settings:
* Navigate to "Edge Certificates."
* Verify that the toggle is active in the "Opportunistic Encryption" section.
* Confirm that the "TLS 1.3" toggle is turned on.
* Ensure that the "Automatic HTTPS Rewrites" toggle is active.

![image](https://github.com/Waiviogit/waivio/assets/67378322/387c40c9-3f3b-4aee-9dd1-dc7213a240dd)