On the map page of the sites, a button will be displayed to add an object via import (Nearby import).
The visibility of this button depends on the "Object editing by users" checkbox. If the checkbox is not selected, the button will be visible to everyone. If it is selected, the button will only be visible to admins and the site owner.
![image](https://github.com/user-attachments/assets/3b71aac2-8c9e-49af-a857-868c90673767)

## Check authorization and vote power
When the button is clicked, a user will be verified that data import authorization is active and that the user's voice strength is sufficient (either the user is on the whitelist or the voice strength is greater than 0.0001).

If neither authorization nor voice strength meets the criteria, there is an error message.
If only one of the conditions is unmet, there is a specific message indicating which one is lacking (either insufficient authorization or insufficient voice strength).

Text:
Data import for Nearby
There is no data import authorization. Please go to the Data Import page and activate it.   // If there is no authorization.
Not enough voting power to perform the data import. // If there is no enough voting power.
OK

![image](https://github.com/user-attachments/assets/b6e97a5a-3e0f-4607-a193-1e80a3592413)

# Nearby
If data import authorization is valid and the voice strength criteria are met, the Nearby modal will be opened.
The modal consists of two steps:
1. Setting search parameters for a request to Google Maps.
2. Preparing the data import.
![image](https://github.com/user-attachments/assets/79b7d06f-85b8-4105-8af7-f989560a3282)

## Search step №1
At the top, there is breadcrumbs similar to the quick modal on dining gifts, consisting of two steps: Search - Data Import.

**Text Title**: Find objects on Google Maps and import to Waivio.

**Set map point**: Select a point on the map. When the user clicks on map, a map icon will appear where the user clicked. The icon will look like a regular point but in solid red. Note text: Zoom in to the maximum level and click to mark the center point for searching nearby objects.

**Search by name in Google Maps (optional)**: This is the second type of request, where both the name and coordinates fields are required. Enter the name in the text field.

**Choose Google Maps type (optional)**: A dropdown to select the type of Google Maps search. User can choose from the supported types listed here: [Google Maps Supported Types](https://developers.google.com/maps/documentation/places/web-service/supported_types?hl=en).

**Submit**: A button to send the request to Google Maps. This can be the first request, which uses coordinates and an optional type, or the second request, which uses the name, coordinates, and an optional type.

**Cancel**: Close the modal and cancel the action.



![image](https://github.com/user-attachments/assets/35e6917e-2fa2-4b3c-a648-a88ff1c02c0c)

## Data import step №2
At the top, there will be breadcrumbs similar to the quick modal on dining gifts, consisting of two steps:  Search - Data Import. 

**Google Maps found objects**: The objects found by Google Maps will be displayed here, each with a checkbox. If a checkbox is selected, the object will be imported; if it is unselected, it will not. By default, all checkboxes are selected. A maximum of 20 objects will be retrieved. There is an address of object after name.

**Tags (optional)**: A field for adding tags. Search is limited to hashtag types. User can add multiple tags. Placeholder: Select tags for imported objects. If restaurants are imported, tags will be added to Cuisine tag category.

**Lists (optional)**: A field for specifying the lists to which the imported objects will be added. Search is limited to list types. You can add multiple lists. Placeholder: Select lists to add the imported objects.

**Import**: "Import" button to start the data import. And pop-up "Data import started successfully" is displayed.

**Cancel**: Close the modal and cancel the action.

**Previous**: Button to return to the previous step.

![image](https://github.com/user-attachments/assets/62918c98-0f3f-442e-8dab-896c943d1d87)

![image](https://github.com/user-attachments/assets/9eca4899-fc65-4cc3-af19-e7d1d7488a7f)


### Additional information
- [map / import] Add object import from map [#6968](https://github.com/Waiviogit/waivio/issues/6968)
- [import / nearby] Fixes for Nearby modal window [#7079](https://github.com/Waiviogit/waivio/issues/7079)
- [maps / import] when importing restaurants it is good that the tag is added to the existing tag category (Cuisine) rather than spawning Pros [#7060](https://github.com/Waiviogit/waivio/issues/7060)