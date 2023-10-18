# Weather indicator light
On this page I will explain how to create light that changes colour based on the weather using Arduino, an LED light strip and the WeatherAPI API.

## Introduction
Ever laid in bed wondering what kind of weather you'll face when you open the curtains in the morning?? Well I have. That's why IntelliVent has added this light to the IntelliVentilator. This way the user can see what the weather is at a single glance.

I'll be guiding you step by step through the process, Pictures, common mistakes and bad jokes included.😄 

## Step 1, Collect the required components:
In this case we'll require

- 1x Arduino Board with wifi functionality (I use the ESP8266)

<img![Afbeelding van WhatsApp op 2023-10-17 om 22 10 39_b4ea1139](https://github.com/Quinesha/IoT/assets/113134070/8eb82d0d-8b46-4afb-8587-918a16e5f765)| width=50>

- 1x LEDstrip
![Afbeelding van WhatsApp op 2023-10-17 om 22 10 39_da61a1ef](https://github.com/Quinesha/IoT/assets/113134070/76e7f692-074a-4323-aa5b-273953023c33)

- 1x usb c to micro usb b cable (or another cable that connects to both your computer and Arduino board that can transfer data)
![Afbeelding van WhatsApp op 2023-10-17 om 22 09 37_1cf98c34](https://github.com/Quinesha/IoT/assets/113134070/ca4909c9-9439-4f96-a496-d4d753464193)

- Install the Arduino IDE:
(install for windows)
https://docs.arduino.cc/software/ide-v1/tutorials/Windows

(install for macOS)
https://docs.arduino.cc/software/ide-v1/tutorials/macOS

- WeatherAPI API account

- The Adafruit NeoPixel library.

## Step 2, connect the cables from the LEDstrip to the Arduino board

- connect the wire from 5V to 3V3
- connect the middle wire (Din) to D5
- connect GND wire to GND

![Afbeelding van WhatsApp op 2023-10-17 om 21 50 53_7273ad4d](https://github.com/Quinesha/IoT/assets/113134070/76b4a0ad-7c68-4b38-b403-3249b2f02a93)

![Afbeelding van WhatsApp op 2023-10-17 om 22 09 37_52755a22](https://github.com/Quinesha/IoT/assets/113134070/2c526122-5ea6-4a96-99f4-a67af4e6e6fd)

Now you're all set :)

## Step 3, connect to you Arduino board:

To connect your Arduino board to your laptop, pc, or whatever else you're using. You'll need a cable capable of transferring data.
I use a usb c to usb b micro as my cable.

![Afbeelding van WhatsApp op 2023-10-17 om 22 05 10_e04d0946](https://github.com/Quinesha/IoT/assets/113134070/dfd570c8-4493-4ece-82de-db8bb9e4cd18)

Now make sure you've selected the right COM. You can check this in the settings of your device. On wondows it looks like this:
settings > bluetooth and devices > devices:

<img width="721" alt="image" src="https://github.com/Quinesha/IoT/assets/113134070/c7ed5de2-cd05-4514-965a-891ec9ce1ea0">

Mine is at COM14, to select a COM click here in the Arduino IDE:
Tools > Port > serial ports > COM14 

<img width="467" alt="image" src="https://github.com/Quinesha/IoT/assets/113134070/e5ab5d3e-8b7f-4992-a958-9e202d417520">


## Step 4, create an WeatherAPI API account & API key
Go to this site and sign up for WeatherAPI. you'll get a free trial for a little under 2 weeks.
you'll find your API key here:
<img width="268" alt="image" src="https://github.com/Quinesha/IoT/assets/113134070/f70c7cab-75b6-4b52-86c5-3b048b80da4b">

copy that key and use in in your code later.

## Step 5, install the Adafruit NeoPixel library
Install the right library in the Arduino IDE

Select the Library manager of the Arduino IDE search for "Adafruit IO Arduino"

<img width="198" alt="image" src="https://github.com/Quinesha/IoT/assets/113134070/5c335852-e8dc-4bea-8652-00b51778b4b6">

Scroll trhough the serach results until you find: "Adafruit AW9523 by Adafruit"
When you've succesfully found the right library, click on install -> install all.

Now wait until it's been installed.

## Step 6, start your Arduino sketch:
I asked ChatGPT to help me write code. This is what it gave me:

<b> make sure your wifi has a bandwitdth of 2,4 GHz, 5 GHz won't work. You can easily do this by connecting your phone to the wifi and creating your own hotspot. then connect you arduino board to your newly made hotspot. (the password might be easier that way too 😋)<b>

```
#include <ESP8266WiFi.h>
#include <ArduinoJson.h>
#include <Adafruit_NeoPixel.h>

const char* ssid = "YOUR_SSID";
const char* password = "YOUR_PASSWORD";
const char* apiKey = "YOUR_WEATHERAPI_API_KEY";
const char* city = "YOUR_CITY";
const char* serverName = "api.weatherapi.com";

#define LED_PIN      D6
#define NUMPIXELS    30

Adafruit_NeoPixel strip = Adafruit_NeoPixel(NUMPIXELS, LED_PIN, NEO_GRB + NEO_KHZ800);

WiFiClient client;

void setup() {
    Serial.begin(115200);

    strip.begin(); // Initialize the LED strip
    strip.show();  // Initialize all pixels to 'off'

    // Connect to Wi-Fi
    WiFi.begin(ssid, password);
    while (WiFi.status() != WL_CONNECTED) {
        delay(1000);
        Serial.println("Connecting to WiFi...");
    }
    Serial.println("Connected to WiFi");
}

void loop() {
    if (client.connect(serverName, 80)) {
        String url = "/v1/current.json?key=" + String(apiKey) + "&q=" + String(city);
        client.print(String("GET ") + url + " HTTP/1.1\r\n" +
                     "Host: " + serverName + "\r\n" + 
                     "Connection: close\r\n\r\n");

        while (client.available() == 0) {
            if (millis() - timeout > 5000) {
                Serial.println("Client Timeout !");
                client.stop();
                return;
            }
        }

        String line = client.readStringUntil('\r');
        DynamicJsonDocument doc(2048);
        deserializeJson(doc, client);
        String weatherCondition = doc["current"]["condition"]["text"].as<String>();
        
        adjustLEDs(weatherCondition);

        client.stop();
    } else {
        Serial.println("Failed to connect to API server");
    }
    delay(60000);
}

void adjustLEDs(String condition) {
    uint32_t color;
    condition.toLowerCase();

    if (condition.indexOf("rain") != -1) {
        color = strip.Color(0, 0, 255);  // Blue for rain
    } else if (condition.indexOf("sunny") != -1 || condition.indexOf("clear") != -1) {
        color = strip.Color(255, 255, 0);  // Yellow for sunny
    } else if (condition.indexOf("cloudy") != -1) {
        color = strip.Color(255, 255, 255);  // White for cloudy
    } else if (condition.indexOf("storm") != -1 || condition.indexOf("thunderstorm") != -1) {
        color = strip.Color(255, 0, 0);  // Red for storm
    } else {
        color = strip.Color(0, 0, 0);  // Off for other conditions
    }

    for (int i = 0; i < strip.numPixels(); i++) {
        strip.setPixelColor(i, color);
    }
    strip.show();
}
```

### First mistake
<img width="388" alt="image" src="https://github.com/Quinesha/IoT/assets/113134070/83f5fd2b-36a4-438c-aa8f-bee3c10873ba">

In order to fix this error you'll need to define the timeout in this part of the code,
starting on line 40:

```
while (client.available() == 0) {
    if (millis() - timeout > 5000) {
        Serial.println("Client Timeout !");
        client.stop();
        return;
    }
}
```
You can do this by replacing the old void loop function with this new one:

```
void loop() {
    if (client.connect(serverName, 80)) {
        String url = "/v1/current.json?key=" + String(apiKey) + "&q=" + String(city);
        client.print(String("GET ") + url + " HTTP/1.1\r\n" +
                     "Host: " + serverName + "\r\n" + 
                     "Connection: close\r\n\r\n");

        unsigned long timeout = millis();
        while (client.available() == 0) {
            if (millis() - timeout > 5000) {
                Serial.println("Client Timeout !");
                client.stop();
                return;
            }
        }

        String line = client.readStringUntil('\r');
        DynamicJsonDocument doc(2048);
        deserializeJson(doc, client);
        String weatherCondition = doc["current"]["condition"]["text"].as<String>();
        
        adjustLEDs(weatherCondition);

        client.stop();
    } else {
        Serial.println("Failed to connect to API server");
    }
    delay(60000);
}

```
Here's the step-by-step guide on how to integrate it:

- In the Arduino code that you have, locate the loop() function. It will start with void loop() { and end with the closing brace }.
- Remove the entire old loop() function, from void loop() { to its closing brace.
- Copy the entire updated loop() function that I provided in the previous answer.
- Paste the updated loop() function into the spot where the old loop() function was in your Arduino code.
- Your code should now have the corrected loop() function in place of the old one.

## Step 7, upload your code to your Arduino board
Upload your code by clicking on the right facing arrow.

<img width="30" alt="image" src="https://github.com/Quinesha/IoT/assets/113134070/4bb33fb2-552e-4fbd-a822-4400ce27919a">

Wait until the code has uploaded anddd watch the magic happen!

### Mistake 2
The code didn't work here, but I'm not sure why. let's troubleshoot.

1. Check what the serial monitor is saying by clicking on this icon:

<img width="46" alt="image" src="https://github.com/Quinesha/IoT/assets/113134070/ae94413b-9d01-43cb-a4c3-63955d8f752d">

(mine is completely empty)
2. Check if the board is connected to your hotspot. (it is)
3. After the request is sent, print the response to the Serial Monitor to ensure you're getting a valid response from WeatherAPI:
```
String response = client.readStringUntil('\n');
Serial.println(response);
```
The serial monitor now displays the following:

<img width="409" alt="image" src="https://github.com/Quinesha/IoT/assets/113134070/702c1820-2822-4de8-8460-f183e88d60e7">

If the Serial Monitor keeps printing "Connecting to WiFi..." repeatedly, it typically means the ESP8266 is struggling to establish a connection with your Wi-Fi network. Here are some steps you can take to troubleshoot and potentially resolve this issue:

- SSID & Password: Double-check the SSID and password in your code to make sure they match exactly with your Wi-Fi network's SSID and password. Remember, they are case-sensitive. (it's all correct in my case)

-Wi-Fi Signal Strength:
Make sure the ESP8266 is within the range of your Wi-Fi router or access point. Try moving the ESP8266 closer to the router and see if that makes a difference. (it's literally right next to is so it should be fine)

- Wi-Fi Mode:
Some users have found success by explicitly setting the Wi-Fi mode:
```
WiFi.mode(WIFI_STA); // Set the ESP8266 to station mode
WiFi.begin(ssid, password);
```
After fiddling with the code a bit I reset back to what it originally was before troubleshooting and it connected to the wifi just fine.. not sure what changed but it'll take it.

<img width="416" alt="image" src="https://github.com/Quinesha/IoT/assets/113134070/681d54ad-49d1-498b-8171-3126242be6da">

ButtTT now there's a new problem....😭 

### Mistake 3
after the wifi problem was fixed I got a new error in the serial monitor:
<img width="403" alt="image" src="https://github.com/Quinesha/IoT/assets/113134070/bbbd0d31-5b56-49cd-8cbe-e50f2692fe37">

I changed to location to Amsterdam and this seemed to have resolved the problem.
<img width="416" alt="image" src="https://github.com/Quinesha/IoT/assets/113134070/b1276d24-9d27-4cf1-97de-cc25e92c3c7f">

### Mistake 4
Now that everything was connected properly I still did not see the LED-strip light up. So I looked more into the API and it seemed the problem was with the weather conditions. The API categorizes these as follows:
```
"condition": {
    "text": "Clear",
    "icon": "//cdn.weatherapi.com/weather/64x64/night/113.png",
    "code": 1000
}
```

That's why I looked into all the possible conditions. Which include:
- clear
- overcast
- sunny
- fog
- rai

I couldnt; find the full list, but I found one for the Google weather API (because there are bound to be similarities, so feel free to experiment) which are: 
```
<conditions>
 <type>PARTLY SUNNY</type>
 <type>SCATTERED THUNDERSTORMS</type>
 <type>SHOWERS</type>
 <type>SCATTERED SHOWERS</type>
 <type>RAIN AND SNOW</type>
 <type>OVERCAST</type>
 <type>LIGHT SNOW</type>
 <type>FREEZING DRIZZLE</type>
 <type>CHANCE OF RAIN</type>
 <type>SUNNY</type>
 <type>CLEAR</type>
 <type>MOSTLY SUNNY</type>
 <type>PARTLY CLOUDY</type>
 <type>MOSTLY CLOUDY</type>
 <type>CHANCE OF STORM</type>
 <type>RAIN</type>
 <type>CHANCE OF SNOW</type>
 <type>CLOUDY</type>
 <type>MIST</type>
 <type>STORM</type>
 <type>THUNDERSTORM</type>
 <type>CHANCE OF TSTORM</type>
 <type>SLEET</type>
 <type>SNOW</type>
 <type>ICY</type>
 <type>DUST</type>
 <type>FOG</type>
 <type>SMOKE</type>
 <type>HAZE</type>
 <type>FLURRIES</type>
 <type>LIGHT RAIN</type>
 <type>SNOW SHOWERS</type>
 <type>ICE/SNOW</type>
 <type>WINDY</type>
 <type>SCATTERED SNOW SHOWERS</type>
</conditions>
```

After this I changed the code to show what weather condition has been parsed so I know if the code works correctly. I changed the function adjustLEDs to this:

```
void adjustLEDs(String condition) {
    uint32_t color;
    condition.toLowerCase();  // Convert the condition to lowercase for consistent checking

    // Debug output to see the parsed condition in the serial monitor
    Serial.println("Parsed Weather Condition: " + condition);

    if (condition.indexOf("rain") != -1) {
        color = strip.Color(0, 0, 255);  // Blue for rainy weather
    } else if (condition.indexOf("clear") != -1) {
        color = strip.Color(255, 105, 180);  // Pink for clear weather
    } else if (condition.indexOf("sunny") != -1) {
        color = strip.Color(255, 255, 0);  // Yellow for sunny weather
    } else if (condition.indexOf("cloud") != -1) {
        color = strip.Color(255, 255, 255);  // White for cloudy weather
    } else if (condition.indexOf("storm") != -1 || condition.indexOf("thunder") != -1) {
        color = strip.Color(255, 0, 0);  // Red for storms
    } else {
        color = strip.Color(0, 255, 0);  // Green for other conditions
    }

    for (int i = 0; i < strip.numPixels(); i++) {
        strip.setPixelColor(i, color);
    }
    strip.show();
}
```
The serial monitor showed as follows:

<img width="436" alt="image" src="https://github.com/Quinesha/IoT/assets/113134070/c6b13efc-636c-4004-8426-4e58aca77335">

Which means the weather condition isn't being parsed correctly.

Let's check some things.

Print the Entire API Response: Before attempting to parse the JSON, print out the entire response to see if the ESP8266 is correctly receiving the expected data.
In the loop() function, after this line:
```
String line = client.readStringUntil('\r');
```
Add:
```
Serial.println(line);  // Print the first line which is typically the HTTP response header
Serial.println(client.readStringUntil('\r'));  // Print the entire response t
```
The serial monitor displays:

<img width="406" alt="image" src="https://github.com/Quinesha/IoT/assets/113134070/21c81a70-c6f0-4bef-ab47-f04318b28bce">

This indicates that the ESP8266 is successfully connecting to the API server and receiving a valid response (HTTP/1.1 200 OK). However, the Parsed Weather Condition: null indicates that the parsing of the JSON data isn't functioning correctly.

To correct this, change the loop function to this:
```
void loop() {
    if (client.connect(serverName, 80)) {
        Serial.println("Successfully connected to the API server!");

        String url = "/v1/current.json?key=" + String(apiKey) + "&q=" + String(city);
        client.print(String("GET ") + url + " HTTP/1.1\r\n" +
                     "Host: " + serverName + "\r\n" + 
                     "Connection: close\r\n\r\n");

        // Wait for a response or timeout
        unsigned long startTime = millis();
        while (client.available() == 0) {
            if (millis() - startTime > 5000) {
                Serial.println("Client Timeout !");
                client.stop();
                return;
            }
        }

        // Read and skip headers
        while (client.available()) {
            String line = client.readStringUntil('\n');
            if (line.length() <= 2) break;  // Empty line, end of headers
        }

        // Now, read the body
        String responseBody = client.readString();

        DynamicJsonDocument doc(2048);
        DeserializationError error = deserializeJson(doc, responseBody);

        if (error) {
            Serial.print("deserializeJson() failed: ");
            Serial.println(error.c_str());
            return;
        }

        String weatherCondition = doc["current"]["condition"]["text"].as<String>();
        Serial.println("Parsed Weather Condition: " + weatherCondition);
        
        adjustLEDs(weatherCondition);

        client.stop();
    } else {
        Serial.println("Failed to connect to API server");
    }
    delay(60000);
}
```
<img width="383" alt="image" src="https://github.com/Quinesha/IoT/assets/113134070/4980b904-580a-425c-8d90-871d4ab21718">

But somehow the lightstrip was not lighting up....

### Final mistake... and it's a dumb one
To fix the code all you have to do is change D6 to D5 on line 11 😢 

## The end 

It Finally works!

<img width="441" alt="image" src="https://github.com/Quinesha/IoT/assets/113134070/35d5d119-aa72-4e27-a886-0fb504b44523">

# The results
```
#include <ESP8266WiFi.h>
#include <ArduinoJson.h>
#include <Adafruit_NeoPixel.h>

const char* ssid = "Quinesha's phone";
const char* password = "phone123";
const char* apiKey = "63968cfc80b34c599ee225943231710";
const char* city = "Istanbul";
const char* serverName = "api.weatherapi.com";

#define LED_PIN      D5
#define NUMPIXELS    15

Adafruit_NeoPixel strip = Adafruit_NeoPixel(NUMPIXELS, LED_PIN, NEO_GRB + NEO_KHZ800);

WiFiClient client;

void setup() {
    Serial.begin(115200);

    strip.begin(); // Initialize the LED strip
    strip.show();  // Initialize all pixels to 'off'

    // Connect to Wi-Fi
    WiFi.begin(ssid, password);
    while (WiFi.status() != WL_CONNECTED) {
        delay(1000);
        Serial.println("Connecting to WiFi...");
    }
    Serial.println("Connected to WiFi");
}

void loop() {
    if (client.connect(serverName, 80)) {
        Serial.println("Successfully connected to the API server!");

        String url = "/v1/current.json?key=" + String(apiKey) + "&q=" + String(city);
        client.print(String("GET ") + url + " HTTP/1.1\r\n" +
                     "Host: " + serverName + "\r\n" + 
                     "Connection: close\r\n\r\n");

        // Wait for a response or timeout
        unsigned long startTime = millis();
        while (client.available() == 0) {
            if (millis() - startTime > 5000) {
                Serial.println("Client Timeout !");
                client.stop();
                return;
            }
        }

        // Read and skip headers
        while (client.available()) {
            String line = client.readStringUntil('\n');
            if (line.length() <= 2) break;  // Empty line, end of headers
        }

        // Now, read the body
        String responseBody = client.readString();

        DynamicJsonDocument doc(2048);
        DeserializationError error = deserializeJson(doc, responseBody);

        if (error) {
            Serial.print("deserializeJson() failed: ");
            Serial.println(error.c_str());
            return;
        }

        String weatherCondition = doc["current"]["condition"]["text"].as<String>();
        Serial.println("Parsed Weather Condition: " + weatherCondition);
        
        adjustLEDs(weatherCondition);

        client.stop();
    } else {
        Serial.println("Failed to connect to API server");
    }
    delay(60000);
}

void adjustLEDs(String condition) {
    uint32_t color;
    condition.toLowerCase();  // Convert the condition to lowercase for consistent checking

    // Debug output to see the parsed condition in the serial monitor
    Serial.println("Parsed Weather Condition: " + condition);

    if (condition.indexOf("rain") != -1) {
        Serial.println("Setting LEDs to blue for rainy weather");
        color = strip.Color(0, 0, 255);  // Blue for rainy weather
    } else if (condition.indexOf("clear") != -1) {
      Serial.println("Setting LEDs to pink for Clear weather");
        color = strip.Color(220, 80, 160);  // Pink for clear weather
    } else if (condition.indexOf("sunny") != -1) {
      Serial.println("Setting LEDs to yellow for sunny weather");
        color = strip.Color(255, 255, 0);  // Yellow for sunny weather
    } else if (condition.indexOf("cloudy") != -1) {
      Serial.println("Setting LEDs to white for cloudy weather");
        color = strip.Color(255, 255, 255);  // White for cloudy weather
    } else if (condition.indexOf("fog") != -1) {
      Serial.println("Setting LEDs to red for foggy weather");
        color = strip.Color(255, 0, 0);  // Red for fog
    } else if (condition.indexOf("storm") != -1) {
      Serial.println("Setting LEDs to red for stormy weather");
        color = strip.Color(128, 0, 128);  // purple for storm
    } else {
      Serial.println("Setting LEDs to green for unknown");
        color = strip.Color(0, 255, 0);  // Green for other conditions
    }

    for (int i = 0; i < strip.numPixels(); i++) {
        strip.setPixelColor(i, color);
    }
    strip.show();
}
```
#### Light rain in Istanbul 18-10-2023, 04:30
![Afbeelding van WhatsApp op 2023-10-18 om 04 37 16_5ad4297e](https://github.com/Quinesha/IoT/assets/113134070/be6c6ecb-0c42-46d5-90a4-75ac018e8cbb)

#### Clear skies in Amsterdam 18-10-2023, 04:32
![Afbeelding van WhatsApp op 2023-10-18 om 04 37 00_892d86f3](https://github.com/Quinesha/IoT/assets/113134070/fb267fe8-6794-4084-a5db-54e550937662)

## Sources
- https://www.weatherapi.com/
- https://www.weatherapi.com/api-explorer.aspx#forecast
- https://chat.openai.com/
- https://stackoverflow.com/questions/1563884/list-of-all-possible-google-weather-api-conditions

