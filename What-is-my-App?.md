# What does my app actually do?
## My recipe app is an app that allows a server to communicate to a client. 

## The client:
### The client is running on the web-page http://localhost:3000/ 
### This website allows you to create and add recipes to a collection.
### This collection is hosted on my MongoDB cluster.
### To add information to the collection the client must communicate with a server that holds the information to the collection.

## The server:
### The server is running on the web-page http://localhost:4000/
### This page holds all of the JSON data that is in the MongoDB collection.
### I have dependencies like "Cors" and "Axios" that allow my server and client to communicate.
### This setup allows my frontend app (React) to make API requests to my backend (Express).
### Example code below shows how I hold access to the MongoDB cluster: 
`//Enable mongoose for your server
 const mongoose = require('mongoose');
 //Connect to cluster using mongoose
 mongoose.connect('mongodb+srv://admin:admin@cluster0.a06sv.mongodb.net/Recipes')
`
### I create the schema, to match the JSON data on mongoose, to send to my frontend to allow it to make changes to it.
### Example schema:
`//Define schema and data model from mongoose
const recipeSchema = new mongoose.Schema({
  name:String,
  image:String,
  description:String,
  ingredients:[{type: String}],//Array
  steps:[{type: String}],//Array 
  times:String,//Could be stored as number but should only be used for display rather than any calculations(may change)
  serves:String,//Could be stored as number but should only be used for display rather than any calculations(may change)
  difficult:String,
  maincategory:String
});` 
### I then finally make ".post" and ".get" requests that communicate with the frontend, using "Axios", to retrieve and submit data.
### Example code:
`app.get('/api/recipes', async (req, res) => {
  const recipes = await recipeModel.find({});
  res.status(200).json({recipes})
});`
### Example code:
`app.post('/api/recipes',async (req, res)=>{
  const {image, name, description, ingredients, steps, times, serves, difficult, maincategory} = req.body;
  const newRecipe = new recipeModel({image, name, description, ingredients, steps, times, serves, difficult, maincategory});
  await newRecipe.save();
  res.status(201).json({"message":"Recipe Added!",Recipe:newRecipe});
})`

## MongoDB Cluster:
### ![image](https://github.com/user-attachments/assets/157d5c15-63ac-49fb-8b66-4e33a96b68f3)
