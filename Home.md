This is a soundcloud clone made with 2 key features: songs and albums. These 2 features function to the best of my ability to mimic the website soundcloud.

We are able to make songs, and if they have good url's they can play through our website. We have the ability to create them, update and edit them, and even delete them. We can also connect them to albums which allows us the ability to get to specific tracks through its album. We have the same functionality to albums as we do in songs (just about pretty much). 

Feel free to check it out: [here](https://soundcloud-clone-by-cj.herokuapp.com)

Here is the schema for the backend 

![CJ's Schema](https://github.com/CJ-Louis/soundCloud_clone/blob/main/schema/Sound%20Cloud%20Diagram.png)

The state in redux should look like so

Our state has a session, songs, and albums

inside of session is the ability to set a user, and that user evaluates to an object of the current user's info

inside of songs, there are objects songs with their id's for keys and there is also an array of all said songs to make the ease of grabbing the data easier

inside of albums is a very similar story to songs, in fact the code for albums mimics very closely the code for songs, so the states have very similar features as well.


All backend routes

https://soundcloud-clone-by-cj.herokuapp.com/api/session

https://soundcloud-clone-by-cj.herokuapp.com/api/users/:userId

https://soundcloud-clone-by-cj.herokuapp.com/api/users/:userId/songs

https://soundcloud-clone-by-cj.herokuapp.com/api/users/:userId/playlists

https://soundcloud-clone-by-cj.herokuapp.com/api/songs

https://soundcloud-clone-by-cj.herokuapp.com/api/songs/:songId

https://soundcloud-clone-by-cj.herokuapp.com/api/songs/current

https://soundcloud-clone-by-cj.herokuapp.com/api/songs/:songId/comments

https://soundcloud-clone-by-cj.herokuapp.com/api/albums

https://soundcloud-clone-by-cj.herokuapp.com/api/albums/current

https://soundcloud-clone-by-cj.herokuapp.com/api/albums/:albumId

https://soundcloud-clone-by-cj.herokuapp.com/api/playlists/current

https://soundcloud-clone-by-cj.herokuapp.com/api/playlists/:playlistId

https://soundcloud-clone-by-cj.herokuapp.com/api/artists/:userId/albums



2.    You should have the following documentation in the Wiki of your GitHub repo by presentation day:
o    Feature document outlining 2 MVP features as well as any additional features.
o    API routes documentation.
o    Database schema image.
o    Redux state pseudocode.

