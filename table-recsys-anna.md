|   DATE   | POSITION |	 ENCERT | ORDRE  |   CLICKS    |
|----------|----------|---------|--------|-------------|-------------------------------------------------------------
|01/05/2018|	12    |	0.002181|0.008606|  47.222     | embedding mean close tracks
	
|02/05/2018|	5     |	0.034829|0.100697|  13.518     |500 most popular tracks
	
|04/05/2018|	12    |	0.089246|0.198724|  7.807      |popular tracks per titls, if no title: 500 most popular tracks
	
|19/05/2018|	22    |	0.130256|0.268972|  3.700      |sub1 model dim = 99 , mincount = 10, no shuffle, average, if no reacks: popularity by titles

|21/05/2018|	25    |	0.129224|0.267934|  3.639      |sub2 model dim = 101, min count = 5, no shuffle, average, if no tracks: popularity by 10 similar titles

|22/05/2018|	19    |	0.142109|0.297442|  3.146      |sub 3 model dim = 100, min count = 5, shuffle, average, if no tracks: popularity by 4 similar titles

|23/05/2018|	20    |	0.142601|0.299639|  3.128      |sub4 model dim = 100, min count = 5, shuffle, average, if no tracks: popularity by similar titles similarity>0.7 and common titles well counted

|24/05/2018|	46    |	0.048003|0.116618|  13.592     |sub 5 model dim = 300, min count = 5, shuffle, average, if no tracks: popularity by similar titles similarity>0.7 and common titles well counted

|26/05/2018|	29    | 0.129721|0.265586|  4.184      |sub 5 model dim = 300, min count = 5, shuffle, average, if no tracks: popularity by similar titles similarity>0.6, top 60,  and common titles well counted

|27/05/2018|	52    |	0.034829|0.100697|  13.518     |
|27/05/2018|	9     |	0.034829|0.100697|  13.518     |






| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |