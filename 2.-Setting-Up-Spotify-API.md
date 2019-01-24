With your Spotify account, you will need to register for a developer account on their <a href="https://developer.spotify.com/dashboard/">website</a>. Don't worry, it is free... so <a href="https://developer.spotify.com/dashboard/">log in here</a>. Once you have logged in, you will need to agree to the terms of service.

<img src="https://github.com/santaimpersonator/Spotify-Album-Cover-Display/blob/master/Sreenshots/Log%20In.PNG" width="500"> <img src="https://github.com/santaimpersonator/Spotify-Album-Cover-Display/blob/master/Sreenshots/Terms%20of%20Service.PNG" width="500">

You will be sent over to the **DASHBOARD**. *Click* either the Create App box or **CREATE A CLIENT ID** button.

<center><img src="https://github.com/santaimpersonator/Spotify-Album-Cover-Display/blob/master/Sreenshots/Create%20App.PNG" width="500"></center>

Name your app, add a description, and select "*what you are building*". Agree to the terms again.

<img src="https://github.com/santaimpersonator/Spotify-Album-Cover-Display/blob/master/Sreenshots/Step%201a.PNG" width="300"> <img src="https://github.com/santaimpersonator/Spotify-Album-Cover-Display/blob/master/Sreenshots/Step%203.PNG" width="300" align="top">

Now that you have setup your App, you will need to do 2 things. Set the redirect URI and retrieve the Client ID and Client Secret for the API.

#### Redireect URI

To set the redirect URI, select *click* the **EDIT SETTINGS** button. Find the entry for *Redirect URIs* and enter `http://esp32.local/callback`.

#### Redireect URI

To grab the Client Secret, *click* the **SHOW CLIENT SECRET**. You will need this information for the settings header file `settings.h` in the Arduino sketch.