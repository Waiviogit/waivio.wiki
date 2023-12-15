Shop tab will replace the Discover tab offering better navigation for products, books, movies, games, etc.

Навигация по вложенным спискам Departments предполагает много уровней и не может быть реализована в рамках одно-уровневых меню, которые в настоящее время используются в интерфейсе Waivio.

При открытии Shop показывается mix из типов объектов (book, movie, game) и крупных тематических разделов products (Electronics, Cosmetics, Outdoors, Clothing, Sports, Auto и т.д.). При переходе на следующий уровень, иерархия должна формироваться автоматически на основании поля [Departments](https://github.com/Waiviogit/waivio/issues/4010).

В средней колонке показываются группы по три товара для каждого пункта с приглашением перейти в раздел.

В правой - фильтры, которые подходят для всех видов товаров в текущем режиме.

![draft](https://user-images.githubusercontent.com/40672850/195417212-ba8e6349-3e46-40f7-956d-3a66cda43d80.png)

В будущем можно будет добавить новые форматы презентации товаров, а также вставки (Trending, Popular, New, Buy again, etc.)

Переходы по меню в левой колонке приводят к перерисовыванию всего экрана со своим URL. В меню показываются новые sub-menus специфичные для выбранного раздела.  

![image](https://user-images.githubusercontent.com/40672850/195417709-d1b974f1-a798-4543-ae75-afd6aed6e912.png)

Линки в меню более высоких уровней выравниваются по левой стороне. Таким образом более оптимально используется пространство в узкой левой колонке. 

В средней колонке формируется path:

![image02](https://user-images.githubusercontent.com/40672850/195423463-d645fc1c-d985-4103-9cee-c28601c74f5e.png)

![image03](https://user-images.githubusercontent.com/40672850/195423542-d4b562f9-828c-4ab5-bd4f-a1cf6e8b8f17.png)

Интерфейс для мобильных устройств хорошо сочетается с уже существующей парадигмой в других секциях.

![image](https://user-images.githubusercontent.com/40672850/195434821-7b89e3f6-7347-49eb-97d7-c526d533f3ee.png)


Original: [#4477](https://github.com/Waiviogit/waivio/issues/4477)

## Additional information
- [shop / no departments] if a product does not have any department, then it is not shown at all in the shop. Such products can be shown in the category Uncategorized [#5039](https://github.com/Waiviogit/waivio/issues/5039)
- [profile / shop] if the store is empty, then the message should be: "This shop does not have any products." If the message is needed when exactly the department is empty, you can say: "There are no products in this department." [#5038](https://github.com/Waiviogit/waivio/issues/5038)
- Add rewards card for shops (user, main, object) [#5251](https://github.com/Waiviogit/waivio/issues/5251)
- [shop / deselect] the product was in the store because the user wrote a review about it. But if he clicks on the heart (claim authority), and then removes the selection (reject authority), then such an object should no longer be shown in his store. [5016](https://github.com/Waiviogit/waivio/issues/5016)
- [shop / Group ID] no need to show products with the same Group ID in the store [#5006](https://github.com/Waiviogit/waivio/issues/5006)
- Add main department for main shop Grocery & Gourmet Food [#5739](https://github.com/Waiviogit/waivio/issues/5739)
- Create cache for main shop [#5164](https://github.com/Waiviogit/waivio/issues/5164)
- [social.gifts / mobile] when displaying shop on a mobile phone, you need to add (Select) to the path line so that there is a clear indication that it can be clicked. Check the operation the first time you visit the site. [#6144](https://github.com/Waiviogit/waivio/issues/6144)
