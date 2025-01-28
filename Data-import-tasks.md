## Additional information
- [import / products] Amazon can only have one product under one ASIN, datafiniti often has duplicates. When importing records with one ASIN, you must select the most recent record, ignore the rest. [#4742](https://github.com/Waiviogit/waivio/issues/4742)
- [import / product] [#4744](https://github.com/Waiviogit/waivio/issues/4744)
  1. the names of departments are best left in the register as they are; 
  2. description to collect and, if possible, run through chatGPT or equivalent; 
  3. avatar - take from PrimaryImage (or 1st), bring to a square (can be a transparent background); 
  4. upload other pictures to gallery 
- [import / books] [#4749](https://github.com/Waiviogit/waivio/issues/4749)
  1. Brand is listed as a publisher; there are as many as 3(!) publishers in the Publisher field - apparently, take only the first one; 
  2. Departments - sometimes written as Categories or taxonomy
- [import / books] Datafiniti announced that the MostRecentPriceAmount field contains the actual price of the product, if it exists, then it makes sense to use it for our Price [#4751](https://github.com/Waiviogit/waivio/issues/4751)
- [import / books] weight must be imported [#4750](https://github.com/Waiviogit/waivio/issues/4750)
- [data import / price] apparently MostRecentPrice is not available in all records on Datadfiniti. It makes sense in its absence to take the price from the secondary fields [#4775](https://github.com/Waiviogit/waivio/issues/4775)
- [data import / group iD] looks like, we can use features / Parent ASIN as the Group ID. For this group of goods, he performs this role (B08RD2P6MJ) [#4776](https://github.com/Waiviogit/waivio/issues/4776)
- [data import / dialog] the user must consciously choose the object type selection field himself (no default value). [#4799](https://github.com/Waiviogit/waivio/issues/4799)
- [data import / book] quite often there is a situation when importing books - two options appear simultaneously: "paperback" and "paperbackpaperback". It would be nice to catch such an option on pre-processing and not add an erroneous option. [#4886](https://github.com/Waiviogit/waivio/issues/4886)
- [data import / RC] an import was initiated and after 1,500 updates the account ran out of RCs (cannot vote although there is still enough VP). We need to add import inhibition when RC goes below, for example, 10% (at this stage this parameter is just hardcoded). [#4848](https://github.com/Waiviogit/waivio/issues/4848)
- [data import / options] it turns out that sometimes options (color, size) are hidden in the prices section and, apparently, they should be taken into account too (possibly if the options are not found in the usual place) [#4847](https://github.com/Waiviogit/waivio/issues/4847)
- [data import / gallery] in many galleries there are empty pictures, also video icons are too small, it also makes sense to ignore them when importing [#4841](https://github.com/Waiviogit/waivio/issues/4841)
- [data import / descriptions] 1. in this case, the product description was under Product Features, points 2 and 3 are already described in other tasks [#4780](https://github.com/Waiviogit/waivio/issues/4780)
- Add Set option categories if objects with the same groupId have no options, when importing (rename to "version") [#4910](https://github.com/Waiviogit/waivio/issues/4910)
- [data import / default] By default, set the voice power limit for imports to 30%. In practice, 75% is reached very quickly. [#4969](https://github.com/Waiviogit/waivio/issues/4969)
- [data import / votes] user WAIV vote value: $0.0034 (according to my estimates, this should have been enough for 120 votes at $0.001), but he was denied import due to low voting power. Probably, we need to cut off only those who have WAIV vote less than $0.0011 (5 updates).
[#4957](https://github.com/Waiviogit/waivio/issues/4957)
- [data import / options] when importing options, their names must be capitalized as a heading (capital letters on all words) [#5031](https://github.com/Waiviogit/waivio/issues/5031)
- Add ChatGPT to rewrite description in import [#5119](https://github.com/Waiviogit/waivio/issues/5119)
- Option will be pulled from amazona (and not from import if there is no flag).
- Added mechanism to check images on duplicates
- If there was no department from the main shop in the import, then one department is added from the main ones that matched with the keywords [#5057](https://github.com/Waiviogit/waivio/issues/5057)
- [data import / books] when creating pages of authors, the description for them is easy to get with chatGPT for the query "tell me more about [person name], the author of [book title]". The results are very accurate. [#5156](https://github.com/Waiviogit/waivio/issues/5156)
- [data import / brand] if the values in the brand / manufacturer / merchant fields are the same, then write update for only one field (in the specified sequence) [#5207](https://github.com/Waiviogit/waivio/issues/5207)
- [data import / book] for products, a rule is introduced that an option can have only one value. The same rule needs to be introduced for importing books. [#5155](https://github.com/Waiviogit/waivio/issues/5155)
- [author / chatGPT] there are times when chatGPT doesn't know the author. These cases should be rejected and the description field should be left empty. [#5203](https://github.com/Waiviogit/waivio/issues/5203)
- [data import / chatGPT] change "Crafted by ChatGPT" to "Description by ChatGPT." and put it as a continuation of the last paragraph, and not on a separate line (too striking, and "crafted" sometimes reads that this product was designed by ChatGPT.) [#5218](https://github.com/Waiviogit/waivio/issues/5218)
- fix to import book options to look for the shortest option [#5239](https://github.com/Waiviogit/waivio/issues/5239)
- It is necessary that regional asins be perceived as asins [#5239](https://github.com/Waiviogit/waivio/issues/5239)
- Add socket for Data import page [#5113](https://github.com/Waiviogit/waivio/issues/5113)
- [data import / large file] an error occurs when uploading a file (35Mb) [#5228](https://github.com/Waiviogit/waivio/issues/5228)
- [data import / book] there was an object book, it had asins. When trying to update a product using this ASIN, a new record was created instead of update and there is no asins in it, although it was in JSON. [#5154](https://github.com/Waiviogit/waivio/issues/5154)
- [data import / dialog] on large files there is a danger of pressing the Submit button again. It is proposed to add a loading indicator to it (similar to ASIN scanner), as well as change the name from Confirm to Submit. [#5227](https://github.com/Waiviogit/waivio/issues/5227)
- [data import / upgrade] there was an old record with an asin number, importing a record with the same asin led to the creation of a new record, instead of upgrading an existing record [#5170](https://github.com/Waiviogit/waivio/issues/5170)
- [data import / type] user mistakenly imported books as products. It would be good to check to avoid such cases. [#5299](https://github.com/Waiviogit/waivio/issues/5299)
- [data import / descriptions] if chatGPT gives an error (As an AI language model...), then there is no need to save such a description, it is better to fill the field with data without specification via chatGPT or, if there is no data, leave the field empty [#5369](https://github.com/Waiviogit/waivio/issues/5369)
- [data import / options] it is desirable to have one value for one kind of options. There is no task to pull out all possible options, you need to understand which value is the most probable. [#5043](https://github.com/Waiviogit/waivio/issues/5043)
- Add rating when importing a file (type product - add to Value category, type book - Rating) from Features field "Overall Rating" [#5280](https://github.com/Waiviogit/waivio/issues/5280)
- [data import / ratings] in this case, there is a rating (recorded in Features), but there is no vote on the rating. From feature "Average Overall Rating"[#5396](https://github.com/Waiviogit/waivio/issues/5396)
- Import: If Chat GPT does not respond, pull description from file [#5400](https://github.com/Waiviogit/waivio/issues/5400)
- Import: If the hive engine is not working, that is, the import is not possible, then you can show the appropriate notification when submitting the import [#5403](https://github.com/Waiviogit/waivio/issues/5403)
- Add additional modal window for import, when user are trying to import books with product type [#5348](https://github.com/Waiviogit/waivio/issues/5348)
- [data import / duplicates] when you re-upload the same json, 4 updates are added. Two updates visible (avatar, description) and two hidden. First, you need to avoid duplicate avatars and descriptions (for example, for chatGPT, do not create a new description if it already exists). Secondly, we need to think about the other two entries. The fact is that in the future we may have automatic gateways and it is impossible to produce records on each check. [#5412](https://github.com/Waiviogit/waivio/issues/5412)
- [data import / errors] Sometimes generating descriptions via ChatGPT causes errors. These errors must be recognized and then: 1. try a different query formulation, 2. use the description from the imported file, 3. leave the field empty [#5306](https://github.com/Waiviogit/waivio/issues/5306)
- Import: The product name is constantly repeated in the text if the description is via ChatGPT [#5499](https://github.com/Waiviogit/waivio/issues/5499)
- Add additional status for import - pending [#5482](https://github.com/Waiviogit/waivio/issues/5482)
- [data import / ratings] ratings need to be imported only for the voice (Value), there is no need to save the value in Features [#5384](https://github.com/Waiviogit/waivio/issues/5384)
- [extension / gallery] many key fields were not included in Json: gallery items, description, weight, dimensions, manufacturer. Some values, such as "Item model number", can also be saved as one of the Product IDs (perhaps this number can be used to find the product in other stores, for example, Wallmart, Target, etc) [#5384](https://github.com/Waiviogit/waivio/issues/5383)
- [data import / failed] the user's HP dropped below 10% and the import stopped. Part of the imports for which there was not a single update, failed instead of slowing down the import. [#5699](https://github.com/Waiviogit/waivio/issues/5699)
- [extension / books] When importing books, not only the selected option is transferred, but also the names of all others [#6174](https://github.com/Waiviogit/waivio/issues/6174)
- [data import / duplicates] during repeated imports, if the pictures are saved locally, they are duplicated each time. Suggestion: form the file name from the checksum of the image to avoid duplicates [#6681](https://github.com/Waiviogit/waivio/issues/6681) - it is for all images. A checksum is always created when we upload an image on Waivio, not only during import.
- Don't load waivio images again, during data import [#6677](https://github.com/Waiviogit/waivio/issues/6677)
- [data import / white list] allow import of products (JSON & Chrome Extension) without voting for updates and check the correctness of updates processing by primary authorship, and not by vote [#6693](https://github.com/Waiviogit/waivio/issues/6693)
- [data import / company ID] added Company ID (googleMaps) to the business, then initiated Upload to Waivio via Extension. A number of fields were added correctly (the import recognized the object), however, the Company ID was duplicated. [#6727](https://github.com/Waiviogit/waivio/issues/6727)
- [data import / tags] Add hashtags for objects while importing (5 tags will be added from the suggested ones if we have them) [#6781](https://github.com/Waiviogit/waivio/issues/6781)
- [import / categories] There is no need to include more than 10 departments (categories) if the object already has 10, when re-importing
[#7015](https://github.com/Waiviogit/waivio/issues/7015)
- [import / votes] Add votes to updates on objects if the object already exists on Waivio. During the import process, user votes should be added if the user is not the author of the update and has not already liked it [#7021](https://github.com/Waiviogit/waivio/issues/7021)
- [whitelist / guest] Add whitelist functionality for guest users. If the user is added to the whitelist, the guest will not be charged mana when importing an object. [#6970](https://github.com/Waiviogit/waivio/issues/6970)
- [data import / recipes] when importing recipes in another locale, the recipe name also needs to be translated into the target language (ProductID, of course, is not). Also, the category name (Tag Cloud) needs to be adapted by analogy with ratings.
[#6948](https://github.com/Waiviogit/waivio/issues/6948)
- [import / recipe] Recipe import [#6916](https://github.com/Waiviogit/waivio/issues/6916)
- [data import / object] Show the imported object link in "Posted Objects" as soon as possible [#7088](https://github.com/Waiviogit/waivio/issues/7088)
- [data import / recipes] Some categories are split into singular/multiple. I would like to avoid this. [#6961](https://github.com/Waiviogit/waivio/issues/6961)
- [data import / recipes] add a check so that it doesn't post generated fields if they already exist (similar to an avatar), so that when re-importing, only the specified fields are added, and only generate if the field doesn't exist. [#6996](https://github.com/Waiviogit/waivio/issues/6996)
- [data import / recipe] Add white background for recipe image during import [#6949](https://github.com/Waiviogit/waivio/issues/6949)
- [import / recipe] Recipe import: The recipe import should be handled in the same manner as other imports in the Data Import tab.
The user will manually create JSON via the table, and any missing fields should be generated using ChatGPT. [#6916](https://github.com/Waiviogit/waivio/issues/6916)
- [guests / bots] All guest accounts (both newly created and already created) should be set to Data Import authorization by default. This will simplify the interface for guests.
[#7147](https://github.com/Waiviogit/waivio/issues/7147)