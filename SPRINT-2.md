# SUB-SYSTEM 2:
 FOREARM

# FABRICATION PLAN:
This fabrication system involves the laser cutting of 4mm acrylic sheet for the fore arm part which have square cuts of the servo motors to fit in and two arms to attach gripper. For this sub-system we have used tower-pro MG995 servo and 1 toy-servo SG90 servo.

# #PROGRAM

#include <Servo.h>

Servo myservo1;

Servo myservo2;

int pos1=0;

int pos2=0;

void setup()

{

myservo1.attach(2);

myservo2.attach(3);

}

void loop()

{

for (pos1 = 0; pos1 \&lt;= 30; pos1 += 1)

{myservo1.write(pos1);

delay(15);}

for(pos1=30; pos1\&gt;=0; pos1 -=1)

{

  myservo1.write(pos1);

  delay(15);

}

for (pos2 = 0; pos2 \&lt;= 30; pos2 += 1)

{myservo2.write(pos2);

delay(15);

}

 for(pos2=30; pos2\&gt;=0; pos1 -=1)

{

  myservo1.write(pos1);

  delay(15);

}

for (pos1 = 0; pos \&lt;= 30; pos += 1)

{myservo2.write(pos2);

delay(15);
}

}

## INTEGRATED PROGRAM OF SPRINT 1 AND SPRINT 2
#include <Servo.h> Servo myservo1; Servo myservo2;

int pos1=0; int pos2=0;

void setup() {

Serial.begin(9600);

pinMode(7,OUTPUT);

pinMode(8,OUTPUT);

pinMode(9,OUTPUT);

pinMode(11,OUTPUT);

myservo1.attach(2);

myservo2.attach(3);

}

void loop() {

digitalWrite(7,HIGH);

digitalWrite(8,HIGH);

digitalWrite(9,LOW);

digitalWrite(11,LOW);

delay(500);

digitalWrite(7,HIGH);

digitalWrite(8,LOW);

digitalWrite(9,LOW);

digitalWrite(11,LOW);

delay(500);

digitalWrite(7,LOW);

digitalWrite(8,HIGH);

digitalWrite(9,LOW);

digitalWrite(11,LOW);

delay(500);

digitalWrite(7,LOW);

digitalWrite(8,LOW);

digitalWrite(9,HIGH);

digitalWrite(11,HIGH);

delay(500);

for (pos1 = 0; pos1 <= 30; pos1 += 1)
{myservo1.write(pos1);
delay(15);}
for(pos1=30; pos1>=0; pos1 -=1)
{
  myservo1.write(pos1);
  delay(15); 
}
for (pos2 = 0; pos2 <= 30; pos2 += 1)
{myservo2.write(pos2);
delay(15);
}

 for(pos2=30; pos2>=0; pos1 -=1)
{
  myservo1.write(pos1);
  delay(15); 
}

for (pos1 = 0; pos <= 30; pos += 1)
{
myservo2.write(pos2); delay(15); }

}

### FUNCTIONALITY TEST
Both the sub-system worked on this function.

IMAGE
![](https://github.com/anandgouda/Anandgouda/blob/master/SAVE_20191209_140412.jpg?raw=true)