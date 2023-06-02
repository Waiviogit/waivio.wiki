Для того, чтобы облегчить пользователям процесс закачки товаров со своих Amazon wish lists на Waivio, предлагается сделать ASIN scanner, которому можно задать URL, из которого он возьмет все доступные ASINs и сделает из них строку запроса, которую можно перенести в Datafinity search (API tab) и потом загрузить JSON файл со всеми найденными в базе товарами.  

![image](https://user-images.githubusercontent.com/40672850/228884003-b314aa50-0a10-4b36-a4ed-41a10237be57.png)

Примеры URLs:
**wish list** - https://www.amazon.ca/hz/wishlist/ls/3QAQLNUZVLO6P?ref_=wl_share 
**best sellers** - https://www.amazon.com/Best-Sellers-Automotive-RV-Parts-Accessories/zgbs/automotive/2258019011/ref=zg_bs_nav_automotive_1
**search requests** - https://www.amazon.com/s?i=stripbooks&bbn=2&rh=n%3A283155%2Cn%3A2%2Cn%3A17745785011%2Cp_72%3A1250221011&s=review-count-rank&dc&ds=v1%3AlvIVTg7qXOHmOLZOpByjHtUufOttKXMoCBHFpc4sHB4&content-id=amzn1.sym.d3975239-6bd6-4ac7-88a5-1781bd35460e&pd_rd_r=b5862791-882a-46f1-834c-ae54d93667ab&pd_rd_w=8A3QR&pd_rd_wg=vgqne&pf_rd_p=d3975239-6bd6-4ac7-88a5-1781bd35460e&pf_rd_r=CTZ6NZ0ZF73HZ50KVWZW&rnid=2&ref=sr_nr_n_11
**product page** - https://www.amazon.ca/dp/B08SPGBHBJ/?coliid=I2S94BDG5JDZND&colid=3QAQLNUZVLO6P&psc=1&ref_=lv_ov_lig_dp_it

Пример формата выдачи данных (строка запроса для Datafiniti):
asins:0241973031 OR asins:0385494785 OR asins:0385486804 OR asins:1529066336 OR asins:0316505110 OR asins:1542030137 OR asins:0007466099 OR asins:006237026X OR asins:1774641690 OR asins:0860685411 OR asins:9082103133 OR asins:061834697X OR asins:1406775061 OR asins:0060730552 OR asins:1509837051 OR asins:0786170298 OR asins:154204295X OR asins:1250312345 OR asins:0007442629


TEXTs:
The ASIN scanner tool can scan any Amazon URL and extract ASIN numbers of products from that webpage. It generates a search query for Datafiniti's product search API tab. Upon finding a match for these products in the Datafiniti database, users can download a JSON file that can be uploaded to Waivio for further processing using the Data Import tool.


ASIN scanner / missing

according to the standard result, hopes to show another result, from which all ASINs that are already there are removed (separate request for new products only)
![image](https://cdn.discordapp.com/attachments/513888637356736530/1096835208453570610/image.png)

## Additional information
- Assin scanner should search for options' asins from amazon page [#5238](https://github.com/Waiviogit/waivio/issues/5238)