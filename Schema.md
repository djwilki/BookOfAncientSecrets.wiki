[[Book_of_Ancient_Secrets_db_schema.png |alt=octocat]]


## Users
| Column Name| Data Type |Details |
| ----------- | ----------- |----------- |
| id | Title       ||
| name   | Text        ||
|username|Text||
|hashed_password|Text||
|email|Text||

## Adventures
| Column Name| Data Type |Details |
| ----------- | ----------- |----------- |
| id | Title       ||
| title   | Text        ||
|description|Text||
|ownerId|Integer||
|published|Boolean||

## Pages
| Column Name| Data Type |Details |
| ----------- | ----------- |----------- |
| id | Title       ||
| name   | Text        ||
|title|Text||
|adventureId|Integer||
|content|Text||

## Characters
| Column Name| Data Type |Details |
| ----------- | ----------- |----------- |
| id | Title       ||
| name   | Text        ||
|text|Integer||
|toId|Integer||
|fromId|Integer||
|ownerId|Text||