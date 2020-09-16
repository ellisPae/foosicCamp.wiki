## Fans
|   Column Name   	| Data Type 	|          Details          	|
|:---------------:	|:---------:	|:-------------------------:	|
| id              	| integer   	| not null, primary key     	|
| username        	| string    	| not null, unique, indexed 	|
| email           	| string    	| not null, unique, indexed 	|
| password_digest 	| string    	| not null, unique          	|
| session_token   	| string    	| not null, unique          	|
| created_at      	| datetime  	| not null                  	|
| updated_at      	| datetime  	| not null                  	|



## Artists
|   Column Name   	| Data Type 	|          Details          	|
|:---------------:	|:---------:	|:-------------------------:	|
| id              	| integer   	| not null, primary key     	|
| email           	| string    	| not null, unique, indexed 	|
| username        	| string    	| not null, unique, indexed 	|
| location        	| string    	|	                        |
| genre           	| string    	| not null                  	|
| password_digest 	| string    	| not null                  	|
| session_token   	| string    	| not null, unique          	|
| created_at      	| datetime  	| not null                  	|
| updated_at      	| datetime  	| not null                  	|


## Tracks
|  Column Name  	| Data Type 	|             Details            	|
|:-------------:	|:---------:	|:------------------------------:	|
| id            	| integer   	| not null, primary key          	|
| artist_id     	| integer   	| not null, foreign key, indexed 	|
| album_id      	| integer   	| foreign key, indexed          	|
| title          	| string    	| not null                       	|
| price         	| integer   	| not null                       	|
| plays          	| integer      	|                                	|      
| release_date  	| date      	|                                	|
| details       	| text      	|                                	|                    	
| lyrics        	| text      	|                                	|
| credits   	        | text      	|                                	|
| created_at    	| datetime  	| not null                       	|
| updated_at    	| datetime  	| not null                       	|
 

## Albums
|  Column Name 	| Data Type 	|             Details            	|
|:------------:	|:---------:	|:------------------------------:	|
| id           	| integer   	| not null, primary key          	|
| artist_id    	| integer   	| not null, foreign key, indexed 	|
| title         | string    	| not null                       	|
| price        	| integer   	| not null                       	|
| genre        	| string    	| not null                       	|
| release_date 	| date      	|                                	|
| description  	| text      	|                                	|
| credits      	| text      	|                                	|
| created_at   	| datetime  	| not null                       	|
| updated_at   	| datetime  	| not null                       	|


## Genres
| Column Name 	| Data Type 	|             Details            	|
|:-----------:	|:---------:	|:------------------------------:	|
| id          	| integer   	| not null, primary key          	|
| type          | string   	| not null         	|


## Wishlists
| Column Name 	| Data Type 	| Details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| fan_id     	| integer   	| foreign key, indexed  	|
| created_at   	| datetime  	| not null                      |
| updated_at   	| datetime  	| not null                      |


## Collections
| Column Name 	| Data Type 	|             Details            	|
|:-----------:	|:---------:	|:------------------------------:	|
| id          	| integer   	| not null, primary key          	|
| fan_id     	| integer   	| not null, foreign key indexed  	|
| created_at  	| datetime  	| not null                       	|
| updated_at  	| datetime  	| not null                       	|


## Follows
| Column Name 	| Data Type 	|             Details            	|
|:-----------:	|:---------:	|:------------------------------:	|
| id          	| integer   	| not null, primary key          	|
| fan_id      	| integer   	| not null, foreign key indexed  	|
| artist_id   	| integer   	| not null, foreign key, indexed 	|
| created_at  	| datetime  	| not null                       	|
| updated_at  	| datetime  	| not null                       	|


