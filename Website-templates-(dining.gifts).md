![image](https://user-images.githubusercontent.com/42100432/92962952-92f9cb00-f426-11ea-9d89-6cc78a4d8b61.png)

-----

Menu items for creating sites are located in the TOOLS section.

dining.gifts is a social webhosting service for guides with second-level domains like: ** pacific.dining.gifts **

Any Waivio user should be able to launch such a social restaurant, food and drink site by specifying the region, filters by object (optional), authorities and business object (like About), and a logo.

Given the fact that both restaurants and dishes have GPS coordinates, the focus of the interface is on the map. Primary interface paradigms should be consistent with commonly used card services, but at the level of objects, user profiles and other service screens, the standard Waivio interface is used.

So, the first screen is a map with a search bar and a Sign in invitation.

![image](https://user-images.githubusercontent.com/42100432/89870166-4c385d00-db6a-11ea-9aeb-3b729ca107cf.png)

A business object and a logo must be specified in the site configuration (if not, the object's avatar is used). In the example - Waivio (business):

![image](https://user-images.githubusercontent.com/42100432/89870820-455e1a00-db6b-11ea-9a76-4525be294da8.png)

Next, "Sign up / Log in" is replaced with one "Sign in" item, which leads to the Hivesigner / Guest login:

![image](https://user-images.githubusercontent.com/42100432/89871115-b8679080-db6b-11ea-9eb3-458f2fdde0d4.png)

After sign in, the editor, notification and profile buttons appear. Clicking on a profile opens an additional menu with transitions to Profile, Feed, Rewards, Settings & Sign out. To return to the map, use the link "<Back".

![image](https://user-images.githubusercontent.com/42100432/89871443-3e83d700-db6c-11ea-876d-b6ea5ba020d6.png)
  
The main navigation mode is map and search. When the user starts entering a search query, a predictive search is launched (Enter does not work even to go to user profiles, since the focus here is on restaurants and dishes):

![image](https://user-images.githubusercontent.com/42100432/89871990-22346a00-db6d-11ea-8072-8e139d55d3f5.png)

The search should be performed not only by the names of restaurants / dishes / drinks, but also by tags, addresses, titles, descriptions and other names.

The predictive results should show the address for the restaurant and the parent for dish and drink.

When you click on the Restaurant, Dish, Drink, User buttons, a full panel opens with cards of the corresponding objects and filters by tag categories for this object:

![image](https://user-images.githubusercontent.com/42100432/89872531-f2399680-db6d-11ea-9675-f8bfeee47af1.png)

The map is also redrawn and filters the points according to the selection.

The user can set additional filters (currently, for now, one value is assumed for each filter):

![image](https://user-images.githubusercontent.com/42100432/89872911-7db32780-db6e-11ea-98d1-986c660ee8e4.png)

On the mobile, the button "View map" is also added, but on the map it is necessary to show which filters the view is limited to, so that the user can easily cancel them.
 

Sample results for Dishes (Drinks by analogy) and users:

![image](https://user-images.githubusercontent.com/42100432/89873264-03cf6e00-db6f-11ea-9692-02b4709c97f2.png)

When switching to objects, while the standard Waivio pages are opened and the "<Back" button is added to return to the selection:

![image](https://user-images.githubusercontent.com/42100432/89873575-81937980-db6f-11ea-880e-17a3c0ec1678.png)


-------

The dining.gifts home page is the same as for the secondary domains, but it is global. The base object is dining.gifts (you still need to create it). While it is not there, the logo is not shown on the map and, accordingly, there is no link to it.



***

***
# Search
* [#3058](https://github.com/Waiviogit/waivio/issues/3058) -if multiple filters are selected, they must be AND-added, narrowing the results rather than expanding them