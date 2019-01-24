## Hardware Assembly

Below is a table of the pin connections used between the matrix panel and SparkFun's ESP32.

## Software:
You will need to install the Arduino IDE to your desktop and have a Spotify account.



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
