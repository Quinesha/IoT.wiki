# Welcome to my manual
On this page I will explain how to connect your Arduino board to telegram. And work with a bot to execute several commands.

## Assignment
For this assignment you'll be connecting your Arduino board to wifi to attempt to connect it to Telegram.
On telegram you'll be using your own chatbot (provided by Telegram) to enter commands.
After this you can control your LEDstrip through Telegram.

## Step 1 
Collect the required components.
In this case we'll require

- 1x Arduino Board
- 1x LEDstrip
- Arduino IDE
- ArduinoJson library

## Step 2
Follow all the steps up to and including: "Control Outputs using Telegram – ESP32/ESP8266 Sketch"
on: https://randomnerdtutorials.com/telegram-control-esp32-esp8266-nodemcu-outputs/

I found this very helpful and this will give you an idea of what we're trying to do here.
I would try and explain it myself but it's 3am and I just miserably failed to do anything after this point.

## Step 3 start crying
Now I'll walk you through what I've tried to do so far.

After finishing the tutorial on the provided site I attempted to connect the LEDstrip through code we have used before. this however did not go as plannen and never fully worked. I got several errors including but not limited to: 

- The LEDstrip just not ligthing up
- All this
```
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino: In function 'void handleNewMessages(int)':
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:91:7: error: 'text' was not declared in this scope
   91 |   if (text == "/red") {
      |       ^~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:93:21: error: 'chat_id' was not declared in this scope
   93 |     bot.sendMessage(chat_id, "LED strip set to RED", "");
      |                     ^~~~~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:96:7: error: 'text' was not declared in this scope
   96 |   if (text == "/green") {
      |       ^~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:98:21: error: 'chat_id' was not declared in this scope
   98 |     bot.sendMessage(chat_id, "LED strip set to GREEN", "");
      |                     ^~~~~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:101:7: error: 'text' was not declared in this scope
  101 |   if (text == "/blue") {
      |       ^~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:103:21: error: 'chat_id' was not declared in this scope
  103 |     bot.sendMessage(chat_id, "LED strip set to BLUE", "");
      |                     ^~~~~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:106:7: error: 'text' was not declared in this scope
  106 |   if (text == "/state") {
      |       ^~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:108:21: error: 'chat_id' was not declared in this scope
  108 |     bot.sendMessage(chat_id, message, "");
      |                     ^~~~~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino: At global scope:
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:112:6: error: redefinition of 'void setup()'
  112 | void setup() {
      |      ^~~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:44:6: note: 'void setup()' previously defined here
   44 | void setup() {
      |      ^~~~~

exit status 1

Compilation error: 'text' was not declared in this scope
```

- And this

```
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:139:6: error: redefinition of 'void handleNewMessages(int)'
  139 | void handleNewMessages(int numNewMessages) {
      |      ^~~~~~~~~~~~~~~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:45:6: note: 'void handleNewMessages(int)' previously defined here
   45 | void handleNewMessages(int numNewMessages) {
      |      ^~~~~~~~~~~~~~~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino: In function 'void handleNewMessages(int)':
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:142:7: error: 'text' was not declared in this scope
  142 |   if (text == "/red") {
      |       ^~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:144:21: error: 'chat_id' was not declared in this scope
  144 |     bot.sendMessage(chat_id, "LED strip set to RED", "");
      |                     ^~~~~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:147:7: error: 'text' was not declared in this scope
  147 |   if (text == "/green") {
      |       ^~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:149:21: error: 'chat_id' was not declared in this scope
  149 |     bot.sendMessage(chat_id, "LED strip set to GREEN", "");
      |                     ^~~~~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:152:7: error: 'text' was not declared in this scope
  152 |   if (text == "/blue") {
      |       ^~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:154:21: error: 'chat_id' was not declared in this scope
  154 |     bot.sendMessage(chat_id, "LED strip set to BLUE", "");
      |                     ^~~~~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:157:7: error: 'text' was not declared in this scope
  157 |   if (text == "/state") {
      |       ^~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:159:21: error: 'chat_id' was not declared in this scope
  159 |     bot.sendMessage(chat_id, message, "");
      |                     ^~~~~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino: At global scope:
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:163:6: error: redefinition of 'void setup()'
  163 | void setup() {
      |      ^~~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:95:6: note: 'void setup()' previously defined here
   95 | void setup() {
      |      ^~~~~

exit status 1

Compilation error: redefinition of 'void handleNewMessages(int)'
```

- Aaaanndd this

```
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino: In function 'void handleNewMessages(int)':
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:91:7: error: 'text' was not declared in this scope
   91 |   if (text == "/red") {
      |       ^~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:93:21: error: 'chat_id' was not declared in this scope
   93 |     bot.sendMessage(chat_id, "LED strip set to RED", "");
      |                     ^~~~~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:96:7: error: 'text' was not declared in this scope
   96 |   if (text == "/green") {
      |       ^~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:98:21: error: 'chat_id' was not declared in this scope
   98 |     bot.sendMessage(chat_id, "LED strip set to GREEN", "");
      |                     ^~~~~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:101:7: error: 'text' was not declared in this scope
  101 |   if (text == "/blue") {
      |       ^~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:103:21: error: 'chat_id' was not declared in this scope
  103 |     bot.sendMessage(chat_id, "LED strip set to BLUE", "");
      |                     ^~~~~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:106:7: error: 'text' was not declared in this scope
  106 |   if (text == "/state") {
      |       ^~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:108:21: error: 'chat_id' was not declared in this scope
  108 |     bot.sendMessage(chat_id, message, "");
      |                     ^~~~~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino: At global scope:
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:112:6: error: redefinition of 'void setup()'
  112 | void setup() {
      |      ^~~~~
C:\Users\Quine\AppData\Local\Temp\.arduinoIDE-unsaved2023910-16612-furlht.7yywa\sketch_oct10a\sketch_oct10a.ino:44:6: note: 'void setup()' previously defined here
   44 | void setup() {
      |      ^~~~~

exit status 1

Compilation error: 'text' was not declared in this scope
```

And many more. I'm too tired to fix it. 

## Conslusion
I have no idea what's wrong. and neither does chatGPT. And the deadline for this manual is today. 
I tried 😢 

## Sources
- https://randomnerdtutorials.com/telegram-control-esp32-esp8266-nodemcu-outputs/
- ChatGPT 
