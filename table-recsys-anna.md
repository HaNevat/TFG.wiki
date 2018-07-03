|   DATE   | POSITION |	 ENCERT | ORDRE  |   CLICKS    |                                                                |
|----------|----------|---------|--------|-------------|----------------------------------------------------------------|
|01/05/2018|	12    |	0.002181|0.008606|  47.222     | embedding mean close tracks                                    |
|02/05/2018|	5     |	0.034829|0.100697|  13.518     |500 most popular tracks                                         |   	
|04/05/2018|	12    |	0.089246|0.198724|  7.807      |TITE popular tracks/title, if no title: 500 most popular tracks |	
|19/05/2018|	22    |	0.130256|0.268972|  3.700      |model dim = 99 , mincount = 10, no shuffle, titles by popularity| 
|21/05/2018|	25    |	0.129224|0.267934|  3.639      |model dim = 101, min count = 5,no shuffle,10titles by popularity| 
|22/05/2018|	19    |	0.142109|0.297442|  3.146      |model dim = 100, min count = 5, shuffle, 4titles by popularity  |
|23/05/2018|	20    |	0.142601|0.299639|  3.128      |model = 100, min= 5, shuffle,by titles similarity>0.7           |          
|24/05/2018|	46    |	0.048003|0.116618|  13.592     |model = 300, min= 5, shuffle,by titles similarity>0.7           |
|26/05/2018|	29    | 0.129721|0.265586|  4.184      |model = 300, min= 5, shuffle,by titles similarity>0.6 top 60    |  
|29/05/2018|	22    |	0.144135|0.296746|  3.3088     |model = 300, min= 5, shuffle,by titles only best title	        |
|01/06/2018|	24/71 |	0.130084|0.287972|  3.0432     |1 track: model=100, else: model=300, by titles only best title  |
|02/06/2018|	42/73 |	0.089194|0.199776|  7.8894     |TITLE top 100 if similarity>0.95, no title: 500 most popular tr.|
|03/06/2018|	32/73 |	0.108556|0.238199|  5.8612     |model 300, title top 60 if sim>0.65 PROBLEM:SYMBOLS ERASED MODEL|                          
|04/06/2018|	33/74 |0.1107876|0.239769|  5.7314     |model 300, title top 60 if sim>0.85 PROBLEM.                    |         |05/06/2018|	38    |0.106629 |0.239894|  61.672     |model 300, title top 20 weighted    PROBLEM.                    |
|13/06/2018| 25/85    |0.176784 |0.314632|    2.9642   |model 300, title top 20 weighted, if sim>0.65                   |
|14/06/2018| 26/88    |0.177398 |0.314831|    2.953   |model 300, title top 1 (if not enough, popular tracks)          |
|17/06/2018| 39/92    |0.154759 |0.296482|    2.8498   |model 300, title top 10, sim>0.7  artists, order by pop (if not enough, mess)        |
|18/06/2018| 42/95    |0.154807 |0.296177|    2.8572   |model 300, title top all sim>0.95  artists, order by pop (if not enough, mess)     |
|20/06/2018| 27/97    |0.180871 |0.323498|    2.7918   |model 300, title top 10, sim>0.95, no artists, filtered by sigmas < 0.1, (if not enough, popular tracks)                                             
|21/06/2018| 29/97    |0.182338 |0.301889|    2.523   |model 300, title top 10, sim>0.95, no artists, filtered by sigmas < 0.1, (if not enough, popular tracks). For playlist with tracks mix similar songs with songs from similar playlists                                             
|23/06/2018| 42/98    |0.164292 |0.300953|    2.8416   |model 300, title top 10, sim>0.95, no artists, filtered by sigmas < 0.1, (if not enough, popular tracks). For playlist with tracks mix similar songs with songs from similar playlists. For playlist with 5 or 10 songs, take songs close the given ones.                                             
|24/06/2018| 48/98    |0.184328 |0.325737|    2.4676   |model 300, title top 10, sim>0.95, no artists, filtered by sigmas < 0.1, (if not enough, popular tracks). For playlist with tracks mix similar songs with songs from similar playlists                                             
|25/06/2018| 28/99    |0.184648 |0.325902|   2.456   |model 300, title top 10, sim>0.95, artists, filtered by sigmas < 0.1, (if not enough, top 20). For playlist with tracks mix similar songs with songs from similar playlists
|27/06/2018| 26/102    | 0.1888 | 0.337484 |   2.4354   |model 300, title top 10, sim>0.6, artists, filtered by sigmas < 0.1, (if not enough, top 20). Borda within tracks and playlist                                          
|30/06/2018| 26/102    | 0.18543 | 0.338456 |   2.2186   |model 300, title top 10, sim>0.6, artists, filtered by sigmas < 0.1, (if not enough, top 20). Borda within tracks and playlist                                          
|







		







