# Prerequisites
- MongoDB Atlas cluster with sample data (see [Lab 9](https://github.com/rochellew/CSCI3020/wiki/Lab-9-%E2%80%90-Intro-to-MongoDB-&-Big-Data) for details if you forgot how).
- VS Code with the MongoDB Plugin
    - You may need to reconnect to your MongoDB cluster (see [Lab 9](https://github.com/rochellew/CSCI3020/wiki/Lab-9-%E2%80%90-Intro-to-MongoDB-&-Big-Data) for details if you forgot how).

# Converting MongoDB queries to aggregation pipelines.

For each of the following queries, create an aggregation pipeline that will achieve the same results. Remember, you'll want to run each of these pipelines separately, but will still need the ```use('sample_mflix);``` statement with each one.

> ℹ️ Paste a screenshot of your pipeline code and some of the results (you may not be able to fit them all in one screenshot) for each of the three pipelines into a Word document and **make sure they are numbered and organized**.

1. Find all movies released in the year 2000.
```JavaScript
// 1. Find all movies released in the year 2000
use("sample_mflix");
db.movies.find({ year: 2000 }, { title: 1, _id: 0 });
```
2. Count how many movies in the database run over 120 minutes.
```JavaScript
// 2. Count how many movies in the database have a runtime greater than 120 minutes
use("sample_mflix");
db.movies.countDocuments({ runtime: { $gt: 120 } });
```
3. Find the 10 highest-rated movies in the database.
```JavaScript
// 3. Find the 10 highest-rated movies in the database
use("sample_mflix");
db.movies.find(
    { "imdb.rating": { $exists: true, $type: "number", $ne: null } },
    { year: 1, title: 1, "imdb.rating": 1, _id: 0 }
).sort({ "imdb.rating": -1 }).limit(10);
```

# Creating New Aggregation Pipelines
Create an aggregation pipeline based on the following two specifications. 
> ℹ️ Add a screenshot of the pipeline code and the results to your Word document. Make sure they're numbered and organized as well. 
4. Group movies by ```genre``` and ```count``` how many movies are in each genre.
5. Calculate the ```average``` IMDB rating for each year between 2000 and 2015.
6. Find the top 3 directors with the most movies, showing their name and movie count.
7. Calculate the average IMDB rating and number of movies for each **decade** from 1950 to 2020.

# Converting Relational Data to JSON
Based on the in-class discussion (see _anime.json_ and _anime.xlsx_ on D2L), convert these tables, currently represented in the relational model, to a **single JSON object**. 

> ℹ️ Save this JSON object to a file called _music.json_. 

artist_id | name | country | formed_year
-- | -- | -- | --
1 | Gorillaz | United Kingdom | 1998
2 | The Beatles | United Kingdom | 1960
3 | Glass Animals | United Kingdom | 2010

album_id | artist_id | title | release_date | total_tracks
-- | -- | -- | -- | --
1 | 1 | Demon Days | 2005-05-11 | 15
2 | 1 | Plastic Beach | 2010-03-03 | 16
3 | 2 | Abbey Road | 1969-09-26 | 17
4 | 2 | Sgt. Pepper's Lonely Hearts Club Band | 1967-06-01 | 13
5 | 3 | How to Be a Human Being | 2016-08-26 | 11
6 | 3 | Dreamland | 2020-08-07 | 16

song_id | album_id | title | duration
-- | -- | -- | --
1 | 1 | Feel Good Inc. | 3:41
2 | 1 | DARE | 4:04
3 | 2 | On Melancholy Hill | 3:53
4 | 3 | Come Together | 4:19
5 | 3 | Here Comes the Sun | 3:05
6 | 4 | Lucy in the Sky with Diamonds | 3:28
7 | 5 | Life Itself | 4:41
8 | 5 | Youth | 3:51 
9 | 6 | Space Ghost Coast to Coast | 3:58 

# Querying the Music Data
- In MongoDB Atlas, create a new **database** called _CSCI3020_, and a new **collection** called _music_. 
- In MongoDB Atlas, click on the _music_ collection in the database browser, then click on _Insert Document_
- Click on the ```{ }``` icon to insert raw BSON text.
- Delete the default value, and paste in the JSON from _music.json_. 
- Write three queries or aggregation pipelines of your choice on the newly-inserted music data. 
> ℹ️ Number these 8 through 10 and, again, paste the query/pipeline code as well as a screenshot of some of the results into your Word document.

# Submission
There are **two artifact** submissions for this lab.
- Convert your Word document to a PDF and submit to the D2L DropBox by the specified due date.
- _music.json_ to be submitted to the D2L DropBox by the specified due date.
