For product, book, service objects, add Related, Add-on, Similar fields.

**Related, Add-on, Similar** - fields that help add objects in right sidebar.

### Edit mode
After the About block, add a new CONNECT block with three fields: Related, Add-on, Similar.

![image](https://user-images.githubusercontent.com/67378322/216324758-ea81c4ed-e7fd-4a85-b5f6-6fb6c5b5ec66.png)



### View mode
It will be displayed in the right sidebar, 5 pieces each and the Show more button.
Sorting - Newly added are displayed below.
By clicking on the Show more button - the entire list of objects will be displayed in feed.
Display order: Related, below Add-on, below Similar, even below Experts, Followers blocks.


![image](https://user-images.githubusercontent.com/67378322/216370422-0130522f-8f10-41f7-a38e-6873474edf33.png)


### Additional
- After adding an update, you need the update to be added to the right place (right sidebar) without reloading the page.
- The name and avatar of the added objects should be pulled up with the actual ones (if the object's name \ avatar has changed, then pull them up to the right sidebar).

### Modal window
- Find object - field for searching an object, general search, no restrictions on the type of object.
- Create new obejct - a link to open the object creation modal, created in a standard way (the necessary update is created and immediately added to the object)

# Related
Related в правом сайдбаре у нас уже есть (например, на ресторанах или там где есть parent и ее childs отображаются в блоке Related)

![image](https://user-images.githubusercontent.com/67378322/216319900-ce415bdd-66aa-4beb-8e70-27a0bd880e3f.png)

### View mode
First display those added by the user, and then our collection related (by parent).
![image](https://user-images.githubusercontent.com/67378322/235602896-578a965f-08b2-4837-8378-66a4c69c634a.png)

# Add-on
The Add-on block is located at the top of the right column. If a product has Add-on links, they will function as a cloud of links for each mentioned product, including links between the mentioned products. Priority is given to those specified on the given object, followed by the others.
![image](https://user-images.githubusercontent.com/67378322/216319990-913fc276-148d-47f1-9713-6ffa2dc6b8a2.png)

### View mode
![image](https://user-images.githubusercontent.com/67378322/235602841-d9abb665-9029-4b54-b19e-2cf965edc0a7.png)

# Similar

![image](https://user-images.githubusercontent.com/67378322/216320071-0ca71743-b2fb-4686-bb5d-46ae5b6b5b97.png)

### View mode
![image](https://user-images.githubusercontent.com/67378322/235602822-6b814d02-f670-4d9d-9f7f-9873fed566ee.png)


***
# Additional information
- [product / similar] Expanding Show more on similar, related and add-on should be done in the middle column so that you can see additional information about these products. Also, the "Show more" link should always be shown in the module (even if there are less than 5 objects). [#5206](https://github.com/Waiviogit/waivio/issues/5206)
- For these new lists (group id, departments, related, similar, add-on, show all on options), you need to add the display of rewards cards (both primary and secondary) if they are (as in lists, for example) [#5243](https://github.com/Waiviogit/waivio/issues/5243)
- Add additional objects for Similar and Related lists, via departments [#5272](https://github.com/Waiviogit/waivio/issues/5272): objects are added based on departments of the object: Related - medium-sized departments; Similar - small.
- Remove expertise from right sidebar, for all blocks (with objects) and expand name with that place [#5312](https://github.com/Waiviogit/waivio/issues/5312)
- [product / add-on] Move the Add-ons block to the top in the right column, it requires maximum visibility [#6724](https://github.com/Waiviogit/waivio/issues/6724)
- [product / add-on] if one product has Add-on links, then they should work as a cloud of links for each mentioned product, include links between the mentioned products. Priority can be given directly to those indicated on a given object, then to the rest. This is how it should work on social.gifts [#6726](https://github.com/Waiviogit/waivio/issues/6726)
- Add a loader when /related, /similar, and /add-on are loading to be displayed on waivio. [#7400](https://github.com/Waiviogit/waivio/issues/7400)