<h1 id="mongodb"> MongoDB :leaves:</h1>

<img src="assets/mongodb.png" align="left" alt="mongodb Logo"  width="80"/>
In this guide we will learn about the most popular noSQL database today!

**MongoDB** is a document-oriented database, which means that it stores data in JSON-like documents. It exposes an API that is very easy to work with, making it very popular among developers.

<h2 id="table-of-contents">:scroll: Table of Contents</h2>


- [MongoDB :leaves:](#mongodb)
  - [:scroll: Table of Contents](#table-of-contents)
  - [:rocket: Introduction](#introduction)
  - [:books: Resources](#resources)
  - [:clipboard: Topics](#topics)
  - [:computer: Installation](#installation)
  - [:dart: Assignments](#assignments)
    - [:dart: Assignment 1 - Football Team Manager](#assignment-1)
    - [:dart: Assignment 2 - Football Team Manager with Mongoose](#assignment-2)
    - [:dart: ★ Assignment 3 - Advanced aggregations](#assignment-bonus)
  - [★ Bonus content](#bonus-content)
    - [★ Transactions](#bonus-transactions)
    - [★ Discriminators](#bonus-discriminators)
    - [★ Sharding & Replica-Sets](#bonus-sharding-replica-sets)

<h2 id="introduction">:rocket: Introduction</h2>

Before we start working with **MongoDB**, we first need to understand what even are databases.

Read the following resources to learn about databases:

1. [Database - Wikipedia](https://en.wikipedia.org/wiki/Database)
2. [Why are Databases Important?](https://databasetown.com/why-are-databases-important/)
3. [SQL vs NoSQL](https://www.youtube.com/watch?v=ZS_kXvOeQ5Y)

Now we are ready to move on to **MongoDB**.

<h2 id="resources">:books: Resources</h2>

- [MongoDB](https://www.mongodb.com/what-is-mongodb) - What is MongoDB?
- [MongoDB - Official Documentation](https://docs.mongodb.com/manual/introduction/) - MongoDB official documentation.
- [MongoDB CRUD Operations](https://docs.mongodb.com/manual/crud/) - MongoDB CRUD Operations.
- [MongoDB Full Tutorial](https://www.youtube.com/watch?v=4yqu8YF29cU) - A great video tutorial on MongoDB.
- [Mongoose](https://mongoosejs.com/) - Mongoose official documentation.

★ *Even though I highly recommend using the above resources, feel free to use any other resource you find online. Just make sure it is up to date and covers the [**topics**](#topics) listed below.*

<h2 id="topics">:clipboard: Topics</h2>

- Basic CRUD operations
  - Create
  - Find
  - Update
  - Delete
- Aggregation operations
  - Aggregation pipeline
  - Aggregation stages
  - Aggregation operators
- Indexes
  - Types of indexes
  - When to use indexes
- Mongoose
  - Schema
  - Models
  - Queries
  - Middleware

<h2 id="installation">:computer: Installation</h2>

For now we'll install MongoDB server on our computer, the same way we would install any other application. Later on when we learn **Docker** we'll cover a better way for using MongoDB.

To install **MongoDb** follow the installation instructions [here](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/).

In short, you'll need to run the following commands:

```bash
sudo apt-get install gnupg curl

curl -fsSL https://pgp.mongodb.com/server-7.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
   --dearmor

echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list

sudo apt-get update

sudo apt-get install -y mongodb-org
```

:information_source: When you finish installing mongoDB, download [MongoDB Compass](https://www.mongodb.com/try/download/compass) as well (**make sure you choose the Ubuntu version**). It's a GUI (Graphical user interface) for mongoDB, and it will make it easier for you to work with mongoDB.

<h2 id="assignments">:dart: Assignments</h2>

<h3 id="assignment-1"> :dart: Assignment 1 - Football Team Manager</h3>

Create an Express server that exposes an API for managing football teams.

The server must use a MongoDB database to store the data. **Using the file system is not allowed.**

## Data Structure

The data should be stored in the database with the following fields:

### Player Data:
- **Player ID**: A unique 9-digit identifier.
- **First Name**: The player's first name.
- **Last Name**: The player's last name.
- **Nationality**: The player's nationality.
- **Number**: The player's jersey number.
- **Cost**: The player's cost.
- **Team**: The team to which the player belongs.

### Team Data:
- **Team Name**: The name of the team (must be unique).
- **Budget**: The team's total budget.

## Constraints

1. Each team can have a maximum of 5 players.
2. A player can only play for one team.
3. The total cost of players on a team must not exceed the team's budget.
4. Team names must be unique.

## API Requirements

The server must expose the following endpoints:

1. **Create a New Team**  
   Adds a new team to the database.

2. **Create a New Player**  
   Adds a new player to the database.

3. **Add a Player to a Team**  
   Assigns a player to a specific team, ensuring all constraints are met.

4. **Get All Players in a Team**  
   Retrieves a list of all players in a specific team.

5. **Search for Players by Name**  
   Retrieves players whose first or last names match a given input (partial matches are allowed).  
   Example: Searching for `"Cris"` or `"naldo"` should return `"Cristiano Ronaldo"`.

6. **Get Players in a Team with a Jersey Number Greater Than or Equal to a Given Value**  
   Retrieves all players in a team whose jersey number is greater than or equal to the provided input.

7. **Get the Top 3 Teams with the Most Brazilian Players**  
   Retrieves the top 3 teams with the most Brazilian players, ordered from the highest to the lowest count.

8. **Move a Player to Another Team**  
   Updates a player's team assignment, ensuring all constraints are met.

9. **Delete a Player**  
   Removes a player from the database.

10. **Delete a Team**  
    Deletes a team from the database. Players belonging to the deleted team should no longer be associated with any team.

## Additional Requirements

1. **Use the Default MongoDB Driver**  
   Use the [MongoDB driver](https://www.npmjs.com/package/mongodb) to interact with the database. Do not use Mongoose or any other ODM.

2. **Indexes**  
   Add appropriate indexes to the database to optimize queries.

3. **Efficient Schema Design**  
   Plan your collections and schema to make the queries as efficient as possible. Seek guidance if needed.

## Notes

- Be sure to validate input and handle errors gracefully.
- Test your API to ensure it meets all constraints and requirements.

<h3 id="assignment-2">:dart: Assignment 2 - Football Team Manager with Mongoose</h3>

Recreate the previous assignment, but this time use Mongoose. Create a schema and model for each collection. Use the model to perform the queries.

Add routes that will perform the following actions:

- Get all Spanish players. The query will return the the player full name along with his team name.
- Get the top 3 most expensive non Spanish players .

<h3 id="assignment-bonus">:dart: ★ Assignment 3 - Advanced aggregations</h3>

Extend the Football Team Management API to include the following advanced functionalities. You may add more data fields to the database if necessary to support these requirements.

## New Data Fields

Enhance the existing schema with the following fields:

### Player Data:
- **Goals Scored**: Total number of goals scored by the player.
- **Matches Played**: Total number of matches played by the player.
- **Average Rating**: The player average rating so far. Should be a number between 0-10 (not necessarily an integer)

### Team Data:
- **Country**: The country the team is based in.

## API Requirements

**Add a New Game Played by a Team**  
   The endpoint should accept an array of players who participated in the game, including the goal scorers and the average rating of each player. It should then update the database with this information.

## New Aggregation Requirements

### 1. Top Scorers by Nationality
Create an endpoint to retrieve the top 3 players with the highest goals scored for each nationality.  

**Example Output** (for `"Brazilian"` players):
```json
[
  { "playerId": "123456789", "firstName": "Neymar", "lastName": "Junior", "goalsScored": 20 },
  { "playerId": "987654321", "firstName": "Vinícius", "lastName": "Junior", "goalsScored": 18 },
  { "playerId": "123123123", "firstName": "Gabriel", "lastName": "Jesus", "goalsScored": 15 }
]
```

### 2. Most Efficient Players
Create an endpoint to retrieve players sorted by their **goals-per-match ratio**, calculated as: GoalsScored / MatchesPlayed

Include a filter for a minimum number of matches played (e.g., at least 10 matches).


### 3. Average Team Performance
Create an endpoint to calculate the average number of goals scored and matches played for all players in a team.

**Example Output** (for `"Team A"`):
```json
{
  "teamName": "Team A",
  "averageGoalsScored": 15.6,
  "averageMatchesPlayed": 25.4
}
```

### 4. Country Representation
Create an endpoint to count the number of teams based in each country, sorted in descending order of team count.  

Include details about each country's total number of teams.

**Example Output**:
```json
[
  { "country": "England", "teamCount": 20 },
  { "country": "Spain", "teamCount": 18 },
  { "country": "Italy", "teamCount": 16 }
]
```



<h1 id="bonus-content">★ Bonus content</h1>

<h3 id="bonus-transactions">★ Transactions</h3>

Read about [mongoDB transactions](https://docs.mongodb.com/manual/core/transactions/).
Make sure you understand what transactions are, why do we need them, how and when to use them.

<h3 id="bonus-discriminators">★ Discriminators</h3>

Read about [mongoDB (mongoose) discriminators](https://mongoosejs.com/docs/discriminators.html).
Like before, you need to understand what discriminators are, why do we need them, how and when to use them.

To better understand discriminators, we can think about them as a way to create a hierarchy of models that inherit from each other. Just like **OOP inheritance**. For example, we can have a model called `Animal`, and two models that inherit from it - `Dog` and `Cat`. The `Dog` and `Cat` models will have all the fields of the `Animal` model, and they can have additional fields of their own.

A real world example for this can be a `User` model, and two models that inherit from it - `Admin` and `Customer`. The `Admin` and `Customer` models will have all the fields of the `User` model, and they can have additional fields of their own.


<h3 id="bonus-sharding-replica-sets">★ Sharding & Replica-Sets</h3>

Read about [MongoDB replication](https://www.mongodb.com/docs/manual/replication/) and [MongoDB sharding](https://www.mongodb.com/docs/manual/sharding/)

This is an important topic to understand, since when you start working on real projects, you will have to deploy your database in a way that will make it scalable, efficient and reliable.
