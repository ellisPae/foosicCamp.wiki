## Users
|   Column Name   	| Data Type 	|          Details          	|
|:---------------:	|:---------:	|:-------------------------:	|
| id              	| integer   	| not null, primary key     	|
| email           	| string    	| not null, unique, indexed 	|
| username        	| string    	| not null, unique, indexed 	|
| genre           	| string    	| not null                  	|
| password_digest 	| string    	| not null                  	|
| session_token   	| string    	| not null, unique          	|
| created_at      	| datetime  	| not null                  	|
| updated_at      	| datetime  	| not null                  	|


## Songs
|  Column Name  	| Data Type 	|             Details            	|
|:-------------:	|:---------:	|:------------------------------:	|
| id            	| integer   	| not null, primary key          	|
| artist_id     	| integer   	| not null, foreign key, indexed 	|
| album_id      	| integer   	| not null, foreign key, indexed 	|
| name          	| string    	| not null                       	|
| price         	| integer   	| not null                       	|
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
| name         	| string    	| not null                       	|
| price        	| integer   	| not null                       	|
| genre        	| string    	| not null                       	|
| release_date 	| date      	|                                	|
| description  	| text      	|                                	|
| credits      	| text      	|                                	|
| created_at   	| datetime  	| not null                       	|
| updated_at   	| datetime  	| not null                       	|