# Database
This project uses [MongoDB](https://www.mongodb.com/) to store application data. You can either use a local or a cloud instance. The only difference is in the Connection string URI that you will enter in the `.env` file. 

## Initial setup
If you are setting up a new instance, you'll want to add data to your database, and for that, you'll want to contact the Anant team at IISc for obtaining all the file. That is your problem. This Wiki will not help you get it. It only helps you after you get it. 
After you get the files, there is an [automated script](https://github.com/canaryGrapher/project-anant-backend/blob/main/src/helpers/uploadToMongo.js) that will push the mxene data on the database for you. You can use the file as follows:
1. Copy the file into your anant data folder. 
2. Create an `.env` file in that folder and structure it as follows: <br />
`MONGODB_URI=mongodb://localhost:27017/anant` <br />
Note that _mongodb://localhost:27017/anant_ is a sample URI. You'll have to change it to the URI you used in your [backend folder](https://github.com/canaryGrapher/project-anant-backend/wiki/Setting-up-the-environment-variables). 
3. Open the anant folder in your terminal and type `node uploadToMongo.js`. This is a very time-consuming process if you are making a full upload. If you want to limit the upload to a few files, set the value of `i` [here](https://github.com/canaryGrapher/project-anant-backend/blob/e67c660289ecf4ecd1285931390edd09097a5caf/src/helpers/uploadToMongo.js#L53) to that many number of uploads and un-comment the `if` statement. 

After this, your database is ready. 

## Cloud instance
If you opt to use the cloud instance, refer to [this video](https://www.youtube.com/watch?v=Ej05tq1220A) if you don't know how to get a connection string in MongoDB Atlas. You can now use the obtained connection string in your application. 