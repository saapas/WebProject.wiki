# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

In this part we made the database for our game.

We did:

Database tables: The tables are made from our ORM models when we run init_db() / db.create_all().

ORM models: We created these models in database/app.py: User, Game, Guess, DailyWord, UserStats.

Access methods: We made helper functions to use the models, for example: create_user, create_game, create_guess, create_daily_word, create_user_stats, get_user, list_user_games.

Populate the database: We filled the database with example data using database/seed_db.py. It creates users, stats, games, guesses, and daily words.

We focused on a small and clean database that works and is easy to understand.


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---
User: A player in the system. A user can have many games and one stats row.

Game: One game session for a user. Stores mode, attempts and result (won/lost).

Guess: One guess inside a game. Stores the guessed word and feedback string.

DailyWord: Stores the daily word for a date. (No FK links in current model.)

UserStats: Stores total statistics for one user (played, won, streak, average guesses).

:pencil2: *The table can have the following structure*
User
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|-|user identifier|Primary Key|referenced by Game.user_id, UserStats.user_id|
|created_at|datetime|NOT NULL|when the user was created|default datetime.utcnow|-|

Game 
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|-|game identifier|Primary Key|referenced by Guess.game_id|
|user_id|integer|Foreign Key -> user.id|owner user id|Foreign Key|user_id -> user.id|
|mode|string(5)|NOT NULL|game mode|-|-|
|attempts|integer|NOT NULL|attempts used|-|-|
|won|boolean|NOT NULL|true if game was won|-|-|
|lost|boolean|NOT NULL|true if game was lost|-|-|

Guess
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|-|guess identifier|Primary Key|-|
|game_id|integer|Foreign Key -> game.id|parent game id|Foreign Key|game_id -> game.id|
|guessed_word|string(5)|NOT NULL|guessed word|-|-|
|feedback|string(100)|NOT NULL|feedback string|-|-|

DailyWord
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|date|datetime|-|date used as key for daily word|Primary Key|-|
|word|string(5)|NOT NULL|daily word for the date|-|-|

UserStats
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|user_id|integer|Foreign Key -> user.id|user id for stats row|Primary Key, Foreign Key|user_id -> user.id|
|games_played|integer|NOT NULL|total games played|-|-|
|games_won|integer|NOT NULL|total games won|-|-|
|win_streak|integer|NOT NULL|current win streak|-|-|
|avg_guesses|float|NOT NULL|average guesses used|-|-|

:pencil2: *Do not forget to include a diagram presenting the relations*

<img width="408" height="420" alt="Database" src="https://github.com/user-attachments/assets/8d04333c-9a86-4e71-8929-a86673460cfd" />

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 