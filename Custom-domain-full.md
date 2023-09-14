This guide explains how to connect a domain, initially created on platforms like GoDaddy, to Waivio. This allows you to construct a website using a Waivio template while still maintaining a custom domain. 
The instructions are divided into three key sections: setting up the domain in Cloudflare, configuring the NS record, and integrating Cloudflare's nameservers on GoDaddy. 
Although GoDaddy is highlighted as an example for domain acquisition, the methods can apply to any similar platform.

## 1. Set up Your Domain with Cloudflare:
1. Go to Cloudflare.
1. If you don't have an account, sign up; otherwise, log in.
1. On the main page, click "Get started." ![image](https://github.com/Waiviogit/waivio/assets/67378322/0cdbca0c-ef86-4676-a8bb-39033543259b)
1. Enter your domain in the provided field and click "Continue." ![image](https://github.com/Waiviogit/waivio/assets/67378322/27c97718-ef7d-401e-b40f-300352728d11)
1. Select the free plan and proceed by clicking "Continue." ![image](https://github.com/Waiviogit/waivio/assets/67378322/142ad312-6524-4d77-809e-8befa153cbdc)
1. You'll now be provided with nameservers specific to Cloudflare. Make a note of these.![image](https://github.com/Waiviogit/waivio/assets/67378322/508bbc79-6807-403c-9804-aabd59aaa774)


## 2. Set Up A Record (NS Type A) to point to Waivio:
(_You can perform this step on either GoDaddy or Cloudflare. Here's how to do it on Cloudflare)_

1. Go to the DNS page in your Cloudflare dashboard.
1. Look for the record type labeled "A."
1. Click the "Edit" button next to it.![image](https://github.com/Waiviogit/waivio/assets/67378322/54eeb954-0403-4afc-b359-4b880088a7ce)
1. Update the IPv4 address field to 206.189.200.117
1. Save the changes.![image](https://github.com/Waiviogit/waivio/assets/67378322/d79abcec-010f-423a-ba2e-049a695788a2)


## 3. Update Nameservers on GoDaddy:
1. * Head to GoDaddy and log in.
1. * Navigate to "DNS Management."
1. * Find and click on the "Nameservers" section.
1. * Click "Change Nameservers."
1. * ![image](https://github.com/Waiviogit/waivio/assets/67378322/5eea7531-85ca-4dcf-ad5f-260c31ec9521)

1. * Select the option "I'll use my own nameservers."
1. * Enter the nameservers provided by Cloudflare in the respective fields.
1. * ![image](https://github.com/Waiviogit/waivio/assets/67378322/3d3164e5-41c3-43e2-9297-7b314df249dc)

1. * Save your changes.
1. * ![image](https://github.com/Waiviogit/waivio/assets/67378322/b7f1e462-574e-46be-9fc1-a15c037e0aac)


1. * Now you can go back to the "Create a website with custom domain" page and successfully create a site on Waivio!