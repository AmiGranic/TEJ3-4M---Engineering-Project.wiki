**TRAFFIC LIGHT SYSTEM**
````
// Define pins for the traffic lights
int redPin = 10;
int yellowPin = 9;
int greenPin = 8;

void setup() {
  // Set the traffic light pins as outputs
  pinMode(redPin, OUTPUT);
  pinMode(yellowPin, OUTPUT);
  pinMode(greenPin, OUTPUT);
}

void loop() {
  // Turn on the green light for 2 seconds
  digitalWrite(greenPin, HIGH);
  delay(2000);

  // Turn off the green light and turn on the yellow light for 2 seconds
  digitalWrite(greenPin, LOW);
  digitalWrite(yellowPin, HIGH);
  delay(2000);

  // Turn off the yellow light and turn on the red light for 2 seconds
  digitalWrite(yellowPin, LOW);
  digitalWrite(redPin, HIGH);
  delay(2000);

  // Turn off all lights
  digitalWrite(greenPin, LOW);
  digitalWrite(yellowPin, LOW);
  digitalWrite(redPin, LOW);

  // Delay before starting the loop again
  delay(100);
}
````
![IMG-4361](https://user-images.githubusercontent.com/131699688/234076107-bc17cba6-8329-47ac-9524-cf5e2e34b324.jpg)
![IMG-4362](https://user-images.githubusercontent.com/131699688/234076113-3a776567-2416-447f-95d3-1bbe7ed86efc.jpg)

**PEDESTRIAN LIGHT SYSTEM**
````
int button = 11; // switch is on pin 12
int redPin = 10;
int yellowPin = 9;
int greenPin = 8;

void setup() {
  // Set the traffic light pins as outputs
  pinMode(redPin, OUTPUT);
  pinMode(yellowPin, OUTPUT);
  pinMode(greenPin, OUTPUT);

  // Set the button pin as input
  pinMode(button, INPUT);

  // Set the traffic light to red initially
  digitalWrite(redPin, HIGH);
}

void loop() {
  if (digitalRead(button) == HIGH){
    delay(15); // software debounce
    if (digitalRead(button) == HIGH) {
      delay(1000);
      // if the switch is HIGH, ie. pushed down - change the lights!
      digitalWrite(redPin, LOW);
      digitalWrite(yellowPin, LOW);
      digitalWrite(greenPin, HIGH);
      delay(5000); // keep the green light on for 5 seconds
      digitalWrite(greenPin, LOW);
      digitalWrite(yellowPin, HIGH);
      delay(2000); // keep the yellow light on for 2 seconds
      digitalWrite(yellowPin, LOW);
      digitalWrite(redPin, HIGH);
    }
  }
}
````
![IMG-4367](https://user-images.githubusercontent.com/131699688/234375426-c76af366-c9df-41e6-872b-48ccccb7ddb0.jpg)
![IMG-4368](https://user-images.githubusercontent.com/131699688/234375444-c43e2b7c-acf5-45ae-8f43-0a0547f42dd4.jpg)

**PEDESTRIAN LIGHT WITH 4 NOTE RANDOM BUZZER**
````
int button = 11; // switch is on pin 11
int redPin = 10;
int yellowPin = 9;
int greenPin = 8;
int buzzerPin = 5;

void setup() {
  // Set the traffic light pins as outputs
  pinMode(redPin, OUTPUT);
  pinMode(yellowPin, OUTPUT);
  pinMode(greenPin, OUTPUT);

  // Set the button pin as input
  pinMode(button, INPUT);

  // Set the buzzer pin as output
  pinMode(buzzerPin, OUTPUT);

  // Set the traffic light to red initially
  digitalWrite(redPin, HIGH);
}

void loop() {
  if (digitalRead(button) == HIGH){
    delay(15); // software debounce
    if (digitalRead(button) == HIGH) {
      delay(1000);
      // if the switch is HIGH, ie. pushed down - change the lights!
      digitalWrite(redPin, LOW);
      digitalWrite(yellowPin, LOW);
      digitalWrite(greenPin, HIGH);

      // Play 4 random notes with the buzzer
      for (int i = 0; i < 4; i++) {
        int note = random(500, 1500);
        int duration = (300);
        tone(buzzerPin, note, duration);
        delay(duration + 20); // add a short pause between notes
      }

      delay(5000); // keep the green light on for 5 seconds
      noTone(buzzerPin); // turn off the buzzer
      digitalWrite(greenPin, LOW);
      digitalWrite(yellowPin, HIGH);
      delay(2000); // keep the yellow light on for 2 seconds
      digitalWrite(yellowPin, LOW);
      digitalWrite(redPin, HIGH);
    }
  }
}
````

![IMG-4375](https://user-images.githubusercontent.com/130621059/234966568-24e3a17b-9f25-4e2a-b7e7-401b73879250.jpg)

**INTERSECTION SKETCH AND INITIAL BREADBOARD SETUP**
![IMG-4386](https://user-images.githubusercontent.com/130621059/235513195-8f21ac1b-9344-4e6d-bb02-488106c431d9.jpg)

![IMG-4385](https://user-images.githubusercontent.com/130621059/235513237-37e49633-39ed-4cdb-a0e7-0ead9c359f0c.jpg)

````
int button1 = 11; // button 1 is on pin 11
int button2 = 7; // button 2 is on pin 12
int redPin = 10;
int yellowPin = 9;
int greenPin = 8;
int buzzerPin = 12;

void setup() {
  // Set the traffic light pins as outputs
  pinMode(redPin, OUTPUT);
  pinMode(yellowPin, OUTPUT);
  pinMode(greenPin, OUTPUT);
  // Set buzzer pin as output
  pinMode(buzzerPin, OUTPUT);
  // Set the button pins as inputs
  pinMode(button1, INPUT);
  pinMode(button2, INPUT);

  // Start the traffic light loop at green initially
  digitalWrite(redPin, LOW);
  digitalWrite(yellowPin, LOW);
  digitalWrite(greenPin, HIGH);
    tone(buzzerPin, 500);
      delay(2000);
      noTone(buzzerPin);  
  delay(5000);
}

void loop() {
  // Check if button 1 is pressed to start at green
  if (digitalRead(button1) == HIGH) {
    delay(15); // software debounce
    if (digitalRead(button1) == HIGH) {
      // Start the traffic light loop at green
      digitalWrite(redPin, LOW);
      digitalWrite(yellowPin, LOW);
      digitalWrite(greenPin, HIGH);
        tone(buzzerPin, 500);
          delay(2000);
          noTone(buzzerPin);      
      delay(5000);
    }
  }
  // Check if button 2 is pressed to start at red
  if (digitalRead(button2) == HIGH) {
    delay(15); // software debounce
    if (digitalRead(button2) == HIGH) {
      // Start the traffic light loop at red
      digitalWrite(redPin, HIGH);
      digitalWrite(yellowPin, LOW);
      digitalWrite(greenPin, LOW);
      delay(7000);
    }
  }
if (digitalRead(button2) == LOW) 
  if (digitalRead(button1) == LOW) {
    // Traffic light loop: red 7 sec, yellow 2 sec, green 5 sec
    digitalWrite(redPin, LOW);
    digitalWrite(yellowPin, LOW);
    digitalWrite(greenPin, HIGH);
    tone(buzzerPin, 500);
      delay(2000);
      noTone(buzzerPin);
      delay(5000);    
    
    digitalWrite(redPin, LOW);
    digitalWrite(yellowPin, HIGH);
    digitalWrite(greenPin, LOW);
    delay(2000);
}
}
````
**INTERSECTION WITH PEDESTRIAN CROSSING SIGNAL AND BUTTON ALONG WITH BUZZER ON GREEN SIGNAL**
````
// Variable used to store the state of the Walk Push Button
int  WalkRequest = 0;  
const  int WalkButton = 2;
const int RedPedLED = 6;
const int WhitePedLED = 7;

//  Setup Variables for Station 1 Traffic Light Components
const int Red1LED =  8;
const int Yellow1LED = 9;
const int Green1LED = 10;

//  Setup Variables  for Station 2 Traffic Light Components
const int Red2LED = 11;
const int Yellow2LED  = 12;
const int Green2LED = 13;

// variables that will change:
volatile  int buttonState = 0;  // variable for monitoring the pushbutton status.

void setup() {
  pinMode(RedPedLED, OUTPUT);  //  Sets all LED's as OUTPUT
  pinMode(WhitePedLED, OUTPUT);
  pinMode(Red1LED,  OUTPUT);
  pinMode(Yellow1LED, OUTPUT);
  pinMode(Green1LED, OUTPUT);
  pinMode(Red2LED, OUTPUT);
  pinMode(Yellow2LED, OUTPUT);
  pinMode(Green2LED,  OUTPUT);
  pinMode(WalkButton, INPUT);  //  Sets Push Button as INPUT

  attachInterrupt(0, pin_ISR, CHANGE);  //  "Watches" in the background for a  button press

  // Set Initial  state of all red LED to HIGH
  digitalWrite (Red1LED, HIGH);
  digitalWrite  (Red2LED, HIGH);
  digitalWrite (RedPedLED, HIGH);
}

void  loop() {
  // put your main code here, to run repeatedly:

  // Station  1 Timing
  delay(2500);  //  2.5 Seconds of Red
  digitalWrite(Red1LED, LOW);  //  Sets Red1 OFF Green ON
  digitalWrite(Green1LED, HIGH);
  delay(7000);  // 7 Seconds of Green
  digitalWrite(Green1LED, LOW);  //  Sets Green1 OFF  Yellow ON
  digitalWrite(Yellow1LED, HIGH);
  delay(3500);  // 3.5 Seconds  of Yellow
  digitalWrite(Yellow1LED, LOW);  //  Sets Yellow1 OFF Red ON
  digitalWrite(Red1LED,  HIGH);

  if (WalkRequest == 1) {  //  If the button has been pressed
    WalkCycle();  //  Exit main loop and run WalkCycle () function
  }

  // Station 2 Timing
  delay(2500);  //  2.5 Seconds of Red
  digitalWrite(Red2LED,  LOW); digitalWrite(Green2LED, HIGH);  //  Sets Red2 OFF Green ON
   delay(7000);  // 7 Seconds of Green
  digitalWrite(Green2LED, LOW); digitalWrite(Yellow2LED,  HIGH);  //  Sets Green2 OFF Yellow ON
  delay(3500);  // 3.5 Seconds of Yellow
  digitalWrite(Yellow2LED, LOW); digitalWrite(Red2LED, HIGH);  //  Sets Yellow2  OFF Red ON

  if (WalkRequest == 1) {  //  If the button has been pressed
    WalkCycle();  //  Exit main loop and run WalkCycle () function
  }
}

void  WalkCycle() {
  delay(2500);  //  2.5 Second delay before "WALK" begins
  digitalWrite (WhitePedLED, HIGH); digitalWrite (RedPedLED, LOW);  // Turn on White  Pedestrian Light
  delay (15000);  // 15 Second delay to allow crossing street
  digitalWrite (WhitePedLED, LOW); digitalWrite(WalkButton, LOW);  // Turn off White  Pedestrian Light
  delay(250);
  for (int x = 0; x < 5; x++) {  // Flash White  Ped LED 5X
    digitalWrite(WhitePedLED, HIGH);
    delay(250);
    digitalWrite(WhitePedLED,  LOW);
    delay(250);
  }
  digitalWrite(RedPedLED, HIGH);
  WalkRequest  = 0; //  Reset Push Button
  asm volatile ("  jmp 0");  // Soft-reset of sketch.  Makes sure Station 1 "MAIN" always gets Green after a walk cycle
}




void  pin_ISR() {
  buttonState = digitalRead(WalkButton);
  (WalkRequest = 1);  //  Walk button has been pressed
  // digitalWrite(WhitePedLED, buttonState);  // Test Light for Interrupt use only during testing!
}
````