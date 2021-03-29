![Schema Outline](https://github.com/alpvyas/slash-line/blob/main/db_images/slash_line_db.png)
## `Users`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|serial|not null, primary key|
|`first_name`|varchar(30)|not null|
|`last_name`|varchar(30)|not null|
|`username`|varchar(30)|not null|
|`email`|varchar(255)|not null, unique|
|`hashedPassword`|binary|not null|


* `Users` `hasMany` `Teams` association
* `Users` `hasMany` `Leagues` association


## `Leagues`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|serial|not null, primary key|
|`name`|varchar(30)|not null, unique|
|`user_id`|integer|not null, foreign key|

* `Leagues` `belongsTo` `Users` association


## `Teams`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|serial|not null, primary key|
|`name`|varchar(30)|not null|
|`user_id`|integer|not null, foreign key|
|`league_id`|integer|not null, foreign key|


* `Teams` `hasMany` `Players` association
* `Teams` `belongsTo` `Leagues` association
* `Teams` `belongsTo` `Users` association


## `Players`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|serial|not null, primary key|
|`first_name`|varchar(30)|not null|
|`last_name`|varchar(30)|not null|
|`number`|integer|not null|
|`irl_team_id`|integer|not null, foreign key|
|`team_id`|integer|not null, foreign key|


* `Players` `belongsTo` `Teams` association


## `IRL_Teams`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|serial|not null, primary key|
|`name`|varchar(30)|not null|


* `IRL_Teams` `hasMany` `Players` association


### Migration order: Users -> Leagues -> Teams -> IRL_Teams -> Players