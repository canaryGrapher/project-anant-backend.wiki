# Environment variables
The application needs some variables for proper functioning. It is pretty useless without it. 

## Adding environment variables
Create a file named `.env.local` in the root directory of the application. This file will contain important information for the application. The structure of the file is as follows:
```.env
DATABASE_URL=
FRONTEND_URL=
MXENE_DOWNLOAD_RESOLVER=
PDB_FILE_RESOLVER=
SUPERTOKENS_CONNECTION_URI=
SUPERTOKENS_API_KEY=
SUPERTOKENS_SOCIAL_FACEBOOK_ID=
SUPERTOKENS_SOCIAL_FACEBOOK_SECRET=
SUPERTOKENS_SOCIAL_GOOGLE_ID=
SUPERTOKENS_SOCIAL_GOOGLE_SECRET=
SUPERTOKENS_SOCIAL_GITHUB_ID=
SUPERTOKENS_SOCIAL_GITHUB_SECRET=
SUPERTOKENS_SOCIAL_APPLE_ID=
SUPERTOKENS_SOCIAL_APPLE_SECRET_ID=
SUPERTOKENS_SOCIAL_APPLE_PRIVATE_KEY=
SUPERTOKENS_SOCIAL_APPLE_TEAM_ID=
```
Refer: [.env.example](https://github.com/canaryGrapher/project-anant/blob/main/.example.env)

## Definition of the variables
* **DATABASE_URL** <br />
This is the connection string URI of MongoDB. If you are running it on your local system, the connection string would be something like _mongodb://localhost:27020/mydb_. However if you choose to go with cloud services like MongoDB Atlas, you can refer to [this page](https://www.mongodb.com/docs/manual/reference/connection-string/) for more info.

* **FRONTEND_URL** <br />
This is the URL of the frontend of the application. If you are running a local instance on the same system, the default value for this should be `http://localhost:3000`. Note that there should be no trailing `/` in the URL.

* **MXENE_DOWNLOAD_RESOLVER** <br />
This is the **absolute path** for the aNANt folder which contains the mxene data. 


* **PDB_FILE_RESOLVER** <br />
This is the **absolute path** for the aNANt folder which contains the mxene data followed by `/pdb`, i.e. copy the `MXENE_DOWNLOAD_RESOLVER` value and add `/pdb` to it. 

* **SUPERTOKENS_CONNECTION_URI** <br />
You'll get this value when you create an app instance at [SuperTokens](https://supertokens.com/)

* **SUPERTOKENS_API_KEY** <br />
You'll get this value when you create an app instance at [SuperTokens](https://supertokens.com/)

* **SUPERTOKENS_SOCIAL_FACEBOOK_ID** and **SUPERTOKENS_SOCIAL_FACEBOOK_SECRET** <br />
Generate your client ID and secret by following the [docs here](https://developers.facebook.com/docs/development/create-an-app) and set the authorization callback URL to http://localhost:3000/auth/callback/facebook, , or use your hosted **frontend domain** instead of http://localhost:3000

* **SUPERTOKENS_SOCIAL_GOOGLE_ID** and **SUPERTOKENS_SOCIAL_GOOGLE_SECRET** <br />
Generate your client ID and secret by following the [docs here](https://support.google.com/cloud/answer/6158849?hl=en) and set the authorization callback URL to http://localhost:3000/auth/callback/google, or use your hosted **frontend domain** instead of http://localhost:3000


* **SUPERTOKENS_SOCIAL_GITHUB_ID** **SUPERTOKENS_SOCIAL_GITHUB_SECRET** <br />
Generate your client ID and secret by following the [docs here](https://docs.github.com/en/developers/apps/creating-an-oauth-app) and set the authorization callback URL to http://localhost:3000/auth/callback/github, or use your hosted **frontend domain** instead of http://localhost:3000


* **SUPERTOKENS_SOCIAL_APPLE_ID**, **SUPERTOKENS_SOCIAL_APPLE_SECRET_ID**, **SUPERTOKENS_SOCIAL_APPLE_PRIVATE_KEY** and *SUPERTOKENS_SOCIAL_APPLE_TEAM_ID** <br />
Generate your client ID and secret by following [this article](https://medium.com/identity-beyond-borders/how-to-configure-sign-in-with-apple-77c61e336003)
and set the authorization callback URL to http://localhost:3002/auth/callback/apple, or use your hosted **backend domain** instead of http://localhost:3002. Note that Apple doesn't allow localhost in the URL.


**Note**: You can keep two files named `.env.development.local` and `.env.production.local` in your folder. This way, while on production, the production one would automatically be selected, and while on development, the development. This is not a requirement, but a suggestion if you are constantly switching between production and development channels. 
