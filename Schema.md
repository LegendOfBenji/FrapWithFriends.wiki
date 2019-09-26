> ## Database Schema

_Users_

|Column Name   	|Data Type     	| Details   	|
|---	        |---	        |---	        |
id    |integer |	not null, primary key
username |	string |	not null, indexed, unique
email |	string |	not null, indexed, unique
password_digest |	string |	not null
session_token |	string |	not null, indexed, unique
event_id   | integer    |   not null
created_at |	datetime |	not null
updated_at |	datetime |	not null

_Locations_

|Column Name   	|Data Type     	| Details   	|
|---|---|---|
|id   |integer   |not null, primary key   |
|user_id   |integer   |allow null   |
|name   |string   |not null   |
|lat    |float    |allow null | (to change once google API is implemented)
|lng    |float    |allow null | (to change once google API is implemented)
|created_at   |datetime   |not null   |
|update_at    |datetime   |not null   |


_Events_

|Column Name   	|Data Type     	| Details   	|
|---|---|---|
|id   |integer   |not null, primary key   |
|user_id   |integer   |allow null   |
|location_id   |integer   |not null   |
|spaces   |integer   |not null   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |

https://github.com/TeaWithStrangers/tws-on-rails/blob/master/db/schema.rb
For Reference