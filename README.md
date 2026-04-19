# MongoDB

**The only MongoDB guide you'll ever need** 👽🌱🌋

This guide will include all the skills you need to learn to get along with MongoDB.

This guide will provide both basics and advanced MongoDB, and will show you how to use MongoDB in a **Node.js** environment. However, the concepts and ideas can be applied to any other environment. The ones that finish this guide from 0-100 **(include all the bonuses)** will officially be able to call themselves a **Senior specialist licensed master MongoDB scientific architect and expert developer**. Don't forget to add it to your LinkedIn profile.

As usual, I will not teach you everything: consider me as a guide - **not a teacher!**.
I won't include any explanations or details. I will include a **List of Topics** with links you can learn from, and **exercises to practice** what you learned.

The **goals** of this guide are:

- Understand the difference between **sql** and **non-sql** databases.
- Learn **what is MongoDB** from 0-100 and **how to use it**.
- **Share the knowledge** we acquired to make it easier to you to learn and have fun with **MongoDB**.
- Supply a set of **Exercises** for you to practice and improve your skills.
- **Bonus Topics** for the ones that want to dive deeper.

⚠️ **The topics are ordered in a way that will make it easier for you to learn. Don't continue to more advanced topic before you fully understand the previous one. So obviously don't continue to bonus topics before you control the basics**

## Table of Contents

- [MongoDB](#mongodb)
  - [Table of Contents](#table-of-contents)
  - [The Basics](#the-basics)
    - [Databases-introduction](#databases-introduction)
    - [MongoDB](#mongodb-1)
      - [Setup](#setup)
      - [Diving in](#diving-in)
        - [Exercise 1](#exercise-1)
        - [Exercise 2](#exercise-2)
  - [Bonus Topics](#bonus-topics)
    - [Advanced Aggregations](#advanced-aggregations)
    - [Transactions](#transactions)
    - [Discriminators](#discriminators)
    - [Sharding \& Replica-Sets](#sharding--replica-sets)

## The Basics

### Databases-introduction

Before we even start learning about databases, and how to use them, we need to understand first what is a database anyway.

Choose one of the following resources to learn about databases:

- [What Is a Database | Oracle Israel](https://www.oracle.com/il-en/database/what-is-database/#link1) - What is a database?
- [What is a Database? | Definition from TechTarget](https://www.techtarget.com/searchdatamanagement/definition/database) - database and what is it used for
- [Introduction to databases - GURU99](https://www.guru99.com/introduction-to-database-sql.html) - What is a Database? Definition, Meaning, Types with Example

After you finish reading, open file named "Verbal-questions", and answer the following questions **in your own words!**:

- Whats the difference between sql and non-sql databases?
- List 3 examples of non-sql databases, what's the difference between them, and what are they used for?
- Non-sql databases pros and cons?
- What type of DB do you think Facebook uses? why?

### MongoDB

MongoDB is a document-oriented database, which means (as you just learned) that it stores data in JSON-like documents. We will learn more about it in the next section.

Read about mongoDB, in their [official website](https://www.mongodb.com/docs/manual/introduction)

Focus on this next topics:

- Introduction
- MongoDB CRUD Operations
- Aggregation Operations
- Data Models
- Indexes - [read here as well](https://dev.to/almogvc/mongodb-optimization-indexes-and-when-to-use-them-38kg)

★ _If you feel that you need more information on any of the topics, feel free to search the web for other resources._

#### Setup

For now we'll install MongoDB server on **our computer**, and use it **locally**. Later on when we'll learn **Docker** you'll understand how to do it in a much better way.

Install MongoDB on your computer. You can find the installation instructions [here](https://docs.mongodb.com/manual/installation/).

When you finish installing mongoDB, download [MongoDB Compass](https://www.mongodb.com/try/download/compass) as well. It's a GUI (Graphical user interface) for mongoDB, and it will make it easier for you to work with mongoDB.

#### Diving in

So, for your first exercise, you'll need to create a database, and perform CRUD operations on it. We will make it is as simple as possible, **for now** :wink: . Later on, you'll get a bit more complicated exercises,  and you'll wish to come back to this level of exercises :punch:.

##### Exercise 1

Create a mongo db that will store the following data about soccer players and soccer teams(store the data however you want):

- Player first name
- Player last name
- Player nationality
- Player number
- Player cost
- Team name
- Team budget
- **Each team has max 5 players - store it in the db how you want**

Insert data to the db as you wish, and perform the following operations.

The DB need to support the following queries:

- Get a player by his first name or last name (query that does'nt have to be a precise match. for example, if the player name is "Cristiano Ronaldo", the query "Cris" or "Ronal" will return the player)
- Get all players of a team
- get all players in a team with number 10 and above
- Get the top 3 teams with most Brazilian players ordered by the most to the least

The task must be performed with the help of a script in NodeJS:

- Use [Mongo driver](https://www.npmjs.com/package/mongodb), not [Mongoose](https://www.freecodecamp.org/news/introduction-to-mongoose-for-mongodb-d2a7aa593c57/).
- The following actions must be defined:
  - A function that will create a document and put it in the appropriate Collection (for each type of document)
  - A function for each query specified above that will print the received documents.
- Indexes must be created within the script itself.
- The Collections must be planned in such a good way that the queries, on average, will work in the best way considering that you have to make sure that they all work as well as possible (they will be fast).
  
★ **Use mongoDB Compass to check yourself, but I'm too lazy to show you how to do it so you'll need to figure it yourself. Have fun! :grimacing:**

##### Exercise 2

Use the db you just created, and preform the following actions:

- Create a function that delete a player by his name (don't forget to delete him from the team as well)
- Create a function that update a player's team by his name
- Create an aggregation that will return all the players from Spain. The query will return only the first name and last name of the player, and the team name. On top of that, return 3 more players (not spanish players) that cost more than more than the average.
  
★ **Solve this exercise with the help of Mongoose, and create Schema and Model for each collection.**

## Bonus Topics

Congratulations! You've finished the basic exercises. Now you can move on to the bonus topics.
Here you'll dive deeper into mongoDB, and learn some more interesting stuff. Here you need to be more independent, and it depend on how much you want to learn. You can choose what topics to learn, none of them or all of them. It's up to you.

**The bonus topics are mostly the readings! You'll have one mission to each topic to practice, but these bonuses are mostly concepts and ideas you can expand your knowledge with.**

### Advanced Aggregations

This part is all about aggregations. You'll learn how to use aggregations to perform more complex queries, and how to use them to get the data you want. You already know what aggregations are, so let's go straight to the exercises.

- Create an aggregation that will return all the Players that a team can buy (the team budget is higher than the player cost). The query will return only the **player last name**, **player cost**, **team name**, and **team budget**. The query will sort the players by the cheapest to the most expensive one. To each player returned, add a field called "nationTeammates" that will return the number of the players from the same nationality that exist in the team.

- **add another db and do a crazy aggregation there :sunglasses:**

### Transactions

Read about [mongoDB transactions](https://docs.mongodb.com/manual/core/transactions/).
You need to understand what transactions are, why do we need them, how and when to use them.

After you finish reading, add transactions to the first exercise existing db.
When you create a player, you need to make sure that the player is added to the team and the team has less than 5 players. If the team has 5 players, the player should not be added to the team. and not be created at all.

### Discriminators

Read about [mongoDB (mongoose) discriminators](https://mongoosejs.com/docs/discriminators.html).
Like before, you need to understand what discriminators are, why do we need them, how and when to use them.

When you finish reading, answer the next question:

Lets say you have a DB with few collections. You have example of 1 document in every collection in assets folder under "discriminator.json". At first, I want you to create these DB with the help of discriminators as you learned.

When you created the DB, I want you to add field to each collection called "reDo" (signals whether I've already seen or read the item in question. if yoy find better name for this field go for it, I'm 5 minutes into it and that's the best I found :) from type "boolean".

Now add to your  the field to your schemas, and add few documents to each collection.

write a function that return the amount of books in our collection, all titles and seasons of tv shows, and all the movies I already watched.  

### Sharding & Replica-Sets

Read about [MongoDB replication](https://www.mongodb.com/docs/manual/replication/) and [MongoDB sharding](https://www.mongodb.com/docs/manual/sharding/)

Get a deep understanding about what are sharding & replica-sets. Unfortunately I can't give you right now exercise about those topics cause as you understood from the readings it's a bit more complicated and to do so we'll need some VMs and it will take time we don't have.

So I just want you to understand the concepts and ideas between sharding & replica-sets.

Answer these questions in the verbal-questions file:

- What is the difference between replication and sharding?
- What is the benefit of replication?
- Does replication affect latency?
- When do we need sharding and when do we need replication?
- Explain the 2 strategies for distributing data across sharded clusters.
