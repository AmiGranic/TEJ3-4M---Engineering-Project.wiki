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
``
``