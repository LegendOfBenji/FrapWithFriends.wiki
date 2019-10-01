> ## Database Schema

_Users_

|Column Name   	|Data Type     	| Details   	|
|---	        |---	        |---	        |
id    |integer |	not null, primary key
username |	string |	not null, indexed, unique
email |	string |	not null, indexed, unique
password_digest |	string |	not null
session_token |	string |	not null, indexed, unique
event_id   |  integer  | allow null |
created_at |	datetime |	not null
updated_at |	datetime |	not null

_Locations_

|Column Name   	|Data Type     	| Details   	|
|---|---|---|
|id   |integer   |not null, primary key   |
|name   |string   |not null, indexed, unique   |
|lat    |float    |allow null | 
|lng    |float    |allow null | 
|created_at   |datetime   |not null   |
|update_at    |datetime   |not null   |

_lat & long to be changed to not null once google API is implemented_

_Events_

|Column Name   	|Data Type     	| Details   	|
|---|---|---|
|id   |integer   |not null, primary key   |
|location_id   |integer   |not null   |
|openings   |integer   |not null   |
|host_id | integer | not null |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |

_attendees_

|Column Name   	|Data Type     	| Details   	|
|---|---|---|
|id   |integer   |not null, primary key   |
|user_id|integer|not null, indexed|
|event_id|integer|not null, indexed|

https://github.com/TeaWithStrangers/tws-on-rails/blob/master/db/schema.rb
For Reference