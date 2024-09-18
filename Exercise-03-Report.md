This assignment was about attaching a simple game on the Pico to a Firebase database. To create multiple, secure users, we implemented an email login process.

We integrated Firebase to store game data (such as response times and user statistics) and securely manage user authentication. Firebase provides a Realtime Database that allows data to be synced across all clients in real-time. Using Firebase's email/password authentication method, we were able to securely log users into the game. Each time a player logged in, their authentication token was retrieved and used to interact with Firebase, which stored game results under their unique user account.

This integration used Firebase's REST API to handle requests for both authentication and data uploads. Every time a user logged in, we sent a request to Firebase's authentication endpoint to get an ID token. This token was then passed with subsequent requests to securely upload the player's game statistics to the Firebase Realtime Database. By using Firebase’s backend services, we could avoid handling sensitive user data directly in the game script, thus enhancing security.

We used REST APIs to interact with Firebase from the Pico. When a user logs in or when game data needs to be uploaded, the Pico sends HTTP requests (using methods like POST or PUT) to Firebase’s REST API endpoints. These requests are structured as JSON objects, containing either user credentials for authentication or the game data to be stored in the database.

Using Firebase’s REST API allows the Pico to remain lightweight and avoids the need for heavy client-side libraries. By leveraging REST APIs, we can easily authenticate users, manage real-time data, and perform operations in a scalable and flexible manner.

One of the challenges that we ran into was a corrupted version of micropython on the pico. As a fix, we nuked the flash and reuploaded micropython. The issue presented itself by saying that the urequest library was not available and the LED was also not turning on. We tried installing the urequest library independently but this actually called the requests library which is too large for the Pico and so the only fix was to reset the flash memory. This issue only presented itself after parts one and two.

We also encountered an issue where the Pico kept returning error -6, which we later identified to be a connection failure. This required adding a wifi connection method that allowed us to hard code wifi authentication data into the code and get a successful internet connection in order to be able to interact with Firebase.

[Demonstration Video](https://drive.google.com/file/d/1JzJvQMeMUqWs3e6AALABzCHDrI3-8ExW/view?usp=sharing)