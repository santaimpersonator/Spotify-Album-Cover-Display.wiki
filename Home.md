## Hardware Assembly

Below is a table of the pin connections used between the matrix panel and SparkFun's ESP32.

## Software:
You will need to install the Arduino IDE to your desktop and have a Spotify account.

### Spotify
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

### Arduino IDE

You can [download the Arduino IDE](http://arduino.cc/en/Main/Software) from their website. They have [installation instructions](https://www.arduino.cc/en/Guide/HomePage)

<b>Note:</b> This section assumes you are using the latest stable version of the Arduino IDE on your desktop. If this is your first time using Arduino, please review our tutorial on <a href="https://learn.sparkfun.com/tutorials/installing-arduino-ide">installing the Arduino IDE.</a> If you have not previously installed an Arduino library, please check out our <a href="https://learn.sparkfun.com/tutorials/installing-an-arduino-library">installation guide.</a>

<ul>
  
  #### Adding ESP 32 to Board Manager
  
  Espressif has made it simple to install the ESP32 core into the Arduino IDE. You can find instructions on their <a href="https://github.com/espressif/arduino-esp32">GitHub page</a>. Otherwise, you can also find instructions on <a href="https://learn.sparkfun.com/tutorials/esp32-thing-hookup-guide#installing-via-arduino-ide-boards-manager"> SparkFun's ESP32 Thing Hookup Guide</a>.
  
  #### Required Libraries
  This code requires several libraries to run. Please make sure to install the folowing libraries through the library manager:
  
  * [JSON Streaming Parser](https://github.com/squix78/json-streaming-parser)
  * [JPEGDecoder](https://github.com/Bodmer/JPEGDecoder)
  * [PxMatrix](https://github.com/2dom/PxMatrix)
  * [Adafruit GFX](https://github.com/adafruit/Adafruit-GFX-Library)

  * [FastLED](https://github.com/FastLED/FastLED) ????

</ul>

#### Copy the Code

This should be obvious, but download/copy the code from this repository. All 4 files should be in the same folder.

#### Settings.h

You will need to modify the settings header file `settings.h` to set the board up for your WiFi and your Spotify API.
Enter in the credentials for your WiFi network. If you are on a corporate or school network, you may need to contact your IT administrator.

#### Uploading
Select the SparkFun ESP32 Thing as your board. Select the port for your board; then upload to the ESP32.

It may take a few minutes for the Arduino IDE to compile the sketch.

#### Get IP Address

Once you have finished uplaoding the sketch, you need to open the Serial Monitor. Remember to set the baudrate to 115200 bps; otherwise, you will see nothing or a bunch of jibberish. You should see the board connecting to your network. Once the ESP32 has connected to your WiFI network, it will display the IP Adress in the Serial Monitor. (_To keep the Serial Monitor from scolling, uncheck the **Autoscroll** box on the lower lefthand corner of the Serial Monitor._)

If you miss this you can reset the board with the **RST** button.
