Original description: [#6835](https://github.com/Waiviogit/waivio/issues/6835)

In order to assists social.gifts website owners in sending backlink request proposals, add "..." visible to admins only next to email field on objects and a drop-down list of options. For now there will be just one action: "Request backlink" which opens a page with an email draft, which can be copied to clipboard.

![image](https://github.com/user-attachments/assets/2572eaf7-8ec6-4e38-bab6-e55153a26c36)

This email populates fields from the page:

```
{{email}} - selected email from the object;
{{project}} - domain name of the social.gifts site;
{{business}} - name of the object;
{{business_link}} - link to this object page on the social.gifts site;
{{map_link}} -  if there is at least one map in the base object, if several - pick the one that includes this object (similar logic as for a click on the map in the listing).
```

If map is not listed in the base object, or this object does not have GPS coordinates, then remove the paragraph about the map and change word "map" to "site" in the next.

TEXT:
```
To: {{email}}
Subject: Boost Visibility for {{business}} with a Simple Backlink to {{project}}

We are excited to inform you that {{business}} is now featured on {{project}}! You can view your listing here:

{{business_link}}

Additionally, {{business}} can be also found on our interactive map:

{{map-link}}

To ensure your listing is accurate and comprehensive, please review it and let us know if any updates are needed.

Proposal: We would like to offer you an opportunity for increased visibility! 

If you add a link to {{project}} from any page on your website, we will feature {{business}} prominently on our map, enhancing its visibility and attracting more potential visitors.
If you’re interested, simply add the link to {{project}} and email us the page URL where the link is placed.

We look forward to your response and hope to collaborate for mutual benefit.

Kind regards,

The {{project}} Team
``` 

Final result
![image](https://github.com/user-attachments/assets/93878997-bb8a-44d9-938d-62b1b40cc418)

 