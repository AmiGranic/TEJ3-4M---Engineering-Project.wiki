Welcome to the TEJ3-4M---Emir and Ami's Engineering-Project wiki!
Code for Traffic Light so far!
````
const int redLED = 10;    // assign pin 9 to red LED
const int yellowLED = 9; // assign pin 10 to yellow LED
const int greenLED = 8; // assign pin 11 to green LED

void setup() {
  pinMode(redLED, OUTPUT);    // set red LED pin as output
  pinMode(yellowLED, OUTPUT); // set yellow LED pin as output
  pinMode(greenLED, OUTPUT);  // set green LED pin as output
}

void loop() {
  digitalWrite(redLED, HIGH);    // red light on for 5 seconds
  delay(5000);                   // wait for 5 seconds
  digitalWrite(redLED, LOW);     // red light off
  digitalWrite(yellowLED, HIGH); // yellow light on for 2 seconds
  delay(2000);                   // wait for 2 seconds
  digitalWrite(yellowLED, LOW);  // yellow light off
  digitalWrite(greenLED, HIGH);  // green light on for 5 seconds
  delay(5000);                   // wait for 5 seconds
  digitalWrite(greenLED, LOW);   // green light off
  digitalWrite(yellowLED, HIGH); // yellow light on for 2 seconds
  delay(2000);                   // wait for 2 seconds
  digitalWrite(yellowLED, LOW);  // yellow light off
}
````
![IMG-4361](https://user-images.githubusercontent.com/131699688/234076107-bc17cba6-8329-47ac-9524-cf5e2e34b324.jpg)
![IMG-4362](https://user-images.githubusercontent.com/131699688/234076113-3a776567-2416-447f-95d3-1bbe7ed86efc.jpg)
