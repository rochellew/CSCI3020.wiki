Onward to Lab 9! This lab will walk you through setting up a MongoDB Atlas account, connecting to your cluster with a connection string and user authentication, and running some basic MongoDB queries on sample data provided to you by MongoDB Atlas. This lab has a couple of prerequisites listed below, and will require you to look some stuff up regarding query syntax and keywords.

# Prerequisites
- VS Code
- MongoDB for VS Code Plugin
  - Paste the following extension ID into the plugin search bar in VS Code:
  - ```mongodb.mongodb-vscode```

# MongoDB Atlas Account Creation
You'll need to make a free account with MongoDB Atlas (found [here](https://www.mongodb.com/lp/cloud/atlas/try4?utm_source=google&utm_campaign=search_gs_pl_evergreen_atlas_core_retarget-brand_gic-null_amers-us-ca_ps-all_desktop_eng_lead&utm_term=mongodb%20atlas&utm_medium=cpc_paid_search&utm_ad=e&utm_ad_campaign_id=14291004479&adgroup=128837427307&cq_cmp=14291004479&gad_source=1&gclid=CjwKCAjw1920BhA3EiwAJT3lSbv4pkmPQBNWyrW0xBYF0rkFfV7BAGx3EyYooVcBkfq156haooX-LRoC1HEQAvD_BwE)) to create the data cluster we'll be using for the next couple of labs/projects. 

# Cluster Setup
The steps for creating your cluster are below. 
> ℹ️ It is possible you could see slightly different layouts than this walkthrough describes, but the process will be the same.
1. Click on the green button that says _Build a Cluster_.
2. Choose the **M0 version**. This is free at the drawback of having minimal system resources (more than enough for a college class, though).
3. Change the name of your cluster to CSCI_3020_Cluster (or another name you find helpful).
4. Don't change any of the other settings, and click the green button that says _Create Deployment_.
## Cluster Security
While Atlas creates your cluster, it will allow you to configure the connection authentication. This is necessary for the later steps in the lab. 
1. Make sure _Username and Password_ stays selected (it's chosen by default).
2. Enter a username and password that you will not forget
   - You can add/remove these users from the Atlas portal, so it is not the end of the world if you forget.
> ⚠️ **We will be using this username and password later, so keep it in mind**.
1. Don't change any of the other settings, and click the green button that says _Finish and Close_.

# Connecting to Your Cluster
At this point, you should be on your cluster dashboard; it may take a few minutes for Atlas to populate your cluster with sample data. Once everything is finished loading in, you can move on to the next step.
> ℹ️ If you are for some reason _not_ redirected to your cluster dashboard after the previous steps, you can click on _Databases_ in the navigation panel on the left side of the screen to get there. 
1. Click on the button that says _Connect_ next to your server name. 
2. Find the option that says _MongoDB for VS Code_. 
3. You will see some steps provided to you by Atlas -- read over those, and copy the connection string. 
4. In VS Code, open the folder you'd like this lab to be stored in.
   - For example, create a folder called *Lab 8* in your Documents folder, and open that in VS Code.
5. Hit ```CTRL+SHIFT+P``` to open the command dialog.
6. Search for the command called ```MongoDB: Connect``` and click on it.
7. Paste the connection string from earlier, replacing the ```<username>``` and ```<password>``` fields with the username and password for the user you created earlier and hit ```ENTER```.
8. You should see an option to *Create playground*. Do so, and a new ```.js``` file should open up.

# Looking at the Data
Back in your browser, navigate to your cluster control panel, and click on _Browse Collections_. This will let you look at the collections of documents in your database. Inside the *sample_mflix* collection, look over the _movies_ documents and familiarize yourself with some of the different JSON keys. When you write your own queries at the end of this lab, you can use this document browser to find the JSON keys you may need.

# MongoDB Queries on Sample Data
At this point, you can run JavaScript queries on your MongoDB cluster. We don't cover any JavaScript in the prior classes, but luckily the query syntax is very intuitive and simple. 

While we haven't inserted any documents into our database yet, Atlas prepopulates new clusters with sample data (```sample_mflix``` is the sample database name). Run the following code snippets inside the playground file to get a feel for what's going on. 

> ℹ️  There are dedicated environments in which you can run MongoDB queries that have more QoL features than VS Code, but since we're in VS Code, it will be necessary to include the ```use(<db name>)``` statement every time we want to run a query. 

```JavaScript
use('sample_mflix'); // choosing a database to use
db.movies.find();    // returns all movie objects
```
```JavaScript
use('sample_mflix');        // choosing a database to use
db.movies.find().limit(2);  // returns first two movie objects
```
```JavaScript
use('sample_mflix');                  // choosing a database to use
db.movies.find({ 'rated': 'TV-PG'});  // returns movies with 'rated' values of 'TV-PG'
```
```JavaScript
use('sample_mflix');                         // choosing a database to use
db.movies.find( { 'year': { $gt:2000 } } );  // returns movies with 'year' values greater than 2000
```
# Writing Your Queries
Write your own queries and use the results to answer the following questions. **Paste your answer as well as the query in a Word document**. 
> ⚠️ **Make sure your Word document is clearly numbered and well-organized.**

> ℹ️ W3Schools is a good resource for query syntax (linked [here](https://www.w3schools.com/mongodb/mongodb_mongosh_find.php)). You will likely need to do a bit of research to write these queries.
1. How many movies do NOT have a genre that is ```Short```?
2. How many movies came out after the year 1995 whose genre is either ```Horror``` or ```Drama```?
3. What are the titles of movies directed by ```Christopher Nolan```?
4. What is the average runtime of movies released in the 1990s?
5. What are the titles of movies that have both ```Robert De Niro``` and ```Al Pacino``` in the cast?
6. What are the top 3 most common genres?
7. What are the titles of movies that have no comments (```num_mflix_comments``` is 0)?

# Submission
Convert your Word document to a PDF and submit it to the D2L DropBox by the specified due date.