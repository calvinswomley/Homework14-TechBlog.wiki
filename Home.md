Welcome to the Homework14-TechBlog wiki!

db schema:
Tables:

User
* id (INTEGER, primary key, not null, auto increment)
* username (STRING )
* password (STRING )

Post
* id (INTEGER, primary key, not null, auto increment)
* title (STRING )
* post_content (STRING )
* user_id (foreign key)
* creation_date

Comment
* id (INTEGER, primary key, not null, auto increment)
* comment_content (STRING )
* creation_date
* user_id (foreign key)
* post_id (foreign key)

Routes
Comment & Post?
* Add
* Update
* Delete

Requirements:
* Heroku Deploy
* MVC Architecture
* Handlebars paridigm
* Sequelize as the ORM
* Express-session NPM package
* Authentication timeout