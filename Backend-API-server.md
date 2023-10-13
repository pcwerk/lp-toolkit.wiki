## Backend API server [#6](https://github.com/pcwerk/lp-toolkit/issues/6)
[pcwerk](https://github.com/pcwerk):
> Setup basic restful API server
> ### Requirements
>  * Define API @shant01 [Create Routes #7](https://github.com/pcwerk/lp-toolkit/issues/7)
>  * Implement rest server @ArtxRod17 @shant01
>  * Test API server @dsant2119

[shant01](https://github.com/shant01):
> * Create Server file in the backend folder
> *  Install Dependencies for Express Server
> *  Making sure server is running on defined port

[johnjtran](https://github.com/johnjtran):
> Can we remove node_modules from the repo and also add it to .gitignore?

[ArtxRod17](https://github.com/ArtxRod17):
> We have created the express server with express, currently located on port: 5050.
> Also Included is a basic route to return the time of the request, to ensure that the front end can successfully interact with it.
> ![image](https://github.com/pcwerk/lp-toolkit/assets/64550798/99069829-02db-49d2-b356-a4528fa47ad2)
> To run the server: Type "node server.js" into the backend directory.
> It will display that it is listening for requests.  
> ![image](https://github.com/pcwerk/lp-toolkit/assets/64550798/02dddca4-1aea-463b-9b64-d866ab2e6388)

[dsant2119](https://github.com/dsant2119):
> ### Verifying timestamp route with postman:
> ![image](https://github.com/pcwerk/lp-toolkit/assets/64550798/f1b17a87-5df3-4715-b202-314875268bea)
> > ### Notes  
> > Created a test branch with Shant's help and attempted to create test framework using Jest but ran into issues getting Jest to work with our project setup. The code we attempted to use required having a database setup and there were other project setup issues. Need to look into it more.

## Create Routes #7

[shant01](https://github.com/shant01):
> * Create routes file
> * Call route in frontend
> * Pass input from the frontend in the request to the route and create a json
> * Create routes.js file and move route into that file from the server.js file to keep things organized and modular

