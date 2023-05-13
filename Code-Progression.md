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

**INTERSECTION SKETCH AND INITIAL BREADBOARD SETUP**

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
const int GreenPedLED = 7;

//  Setup for Traffic Light #1 
const int Red1LED =  8;
const int Yellow1LED = 9;
const int Green1LED = 10;

//  Setup for Traffic Light #2
const int Red2LED = 11;
const int Yellow2LED  = 12;
const int Green2LED = 13;

// Setup for watching button
volatile  int buttonState = 0;  // variable for watching the pushbutton status.

// Sets all LED's and the button as OUTPUT
void setup() {
  pinMode(RedPedLED, OUTPUT);  
  pinMode(GreenPedLED, OUTPUT);
  pinMode(Red1LED,  OUTPUT);
  pinMode(Yellow1LED, OUTPUT);
  pinMode(Green1LED, OUTPUT);
  pinMode(Red2LED, OUTPUT);
  pinMode(Yellow2LED, OUTPUT);
  pinMode(Green2LED,  OUTPUT);
  pinMode(WalkButton, INPUT);  

  attachInterrupt(0, pin_ISR, CHANGE);  //  Watches in the background for a  button press

  // Set Initial  state of all red LED's to HIGH
  digitalWrite (Red1LED, HIGH);
  digitalWrite  (Red2LED, HIGH);
  digitalWrite (RedPedLED, HIGH);
}

void  loop() {

  // Traffic light #1 Timing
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
    WalkCycle();  //  Exit main loop and run WalkCycle
  }

  // Traffic light #2 Timing
  delay(2500);  //  2.5 Seconds of Red
  digitalWrite(Red2LED,  LOW); digitalWrite(Green2LED, HIGH);  //  Sets Red2 OFF Green ON
   delay(7000);  // 7 Seconds of Green
  digitalWrite(Green2LED, LOW); digitalWrite(Yellow2LED,  HIGH);  //  Sets Green2 OFF Yellow ON
  delay(3500);  // 3.5 Seconds of Yellow
  digitalWrite(Yellow2LED, LOW); digitalWrite(Red2LED, HIGH);  //  Sets Yellow2  OFF Red ON

  if (WalkRequest == 1) {  //  If the button has been pressed
    WalkCycle();  //  Exit main loop and run WalkCycle 
  }
}
void  WalkCycle() {
  delay(2500);  //  2.5 Second delay before "WALK" begins
  digitalWrite (GreenPedLED, HIGH); digitalWrite (RedPedLED, LOW);  // Turn on Green  Pedestrian Light
  delay (5000);  // 15 Second delay to allow crossing street
  digitalWrite (GreenPedLED, LOW); digitalWrite(WalkButton, LOW);  // Turn off Green  Pedestrian Light
  delay(250);
  for (int x = 0; x < 10; x++) {  // Flash Green Ped LED 10 times
    digitalWrite(GreenPedLED, HIGH);
    delay(750);
    digitalWrite(GreenPedLED,  LOW);
    delay(259);
  }
  digitalWrite(RedPedLED, HIGH);
  WalkRequest  = 0; //  Reset Push Button
  asm volatile ("  jmp 0");  // back to the top
}

//This is part of the button watching code
void  pin_ISR() {
  buttonState = digitalRead(WalkButton);
  (WalkRequest = 1);  //  This means the walk button has been pressed
}
````
