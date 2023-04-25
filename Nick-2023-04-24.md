Welcome to the Arduino-Project---TEJ3M-4M Day 1 wiki

![](https://mail.google.com/mail/u/0?ui=2&ik=b96a4622ec&attid=0.1&permmsgid=msg-f:1764154435906889289&th=187b891cd128e649&view=fimg&fur=ip&sz=s0-l75-ft&attbid=ANGjdJ82_LuVXgkyrIQYQz63zojHBNpRDH0QvC0qXZwB33S7hkkeqNG5CXJ4aaCGl9WSnTab_bFQV5B7K2kZEuqa0gDBnuEMqM3AnLUFUO_QfWScbWSM8Xa4zJ2NuLk&disp=emb&realattid=41b248f038582177_0.1.1)

```
// Code 
int red = 10;
int yellow = 9;
int green = 8;

void setup() {
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
}

void loop() {
  changeLights();
  delay(15000);
}

void changeLights(){
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  delay(3000);

  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  delay(5000);

  digitalWrite(yellow, HIGH);
  delay(2000);

  digitalWrite(yellow, LOW);
  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  delay(3000);
}// Code 
int red = 10;
int yellow = 9;
int green = 8;

void setup() {
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
}

void loop() {
  changeLights();
  delay(15000);
}

void changeLights(){
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  delay(3000);

  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  delay(5000);

  digitalWrite(yellow, HIGH);
  delay(2000);

  digitalWrite(yellow, LOW);
  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  delay(3000);
}
```
