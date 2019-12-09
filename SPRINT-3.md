# SUB-SYSTEM NAME: 
GRIPPER

# FABRICATION DETAILS:
For this sub-system we have used 4mm acrylic sheet which is cut through laser printing. We have used 1 toy-servo SG90 for gripping the object.

INTERGRATED PROGRAM
#include <Servo.h> Servo myservo1; Servo myservo2; Servo myservo3;

int pos1=0; int pos2=0; int pos3=0;

void setup() {

Serial.begin(9600);

pinMode(7,OUTPUT);

pinMode(8,OUTPUT);

pinMode(9,OUTPUT);

pinMode(11,OUTPUT);

myservo1.attach(2);

myservo2.attach(3);

myservo3.attach(4);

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
for (pos1 = 0; pos1 <= 90; pos1 += 1)
{
myservo1.write(pos1);
delay(15);
}
for(pos1=90; pos1>=0; pos1 -=1)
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

for (pos3 = 0; pos3<= 60; pos3 += 1)
{
  myservo3.write(pos3);
  delay(15); 
} for (pos3 = 60; pos3 <= 0; pos1 += 1) { myservo3.write(pos3); delay(15);}

}

}


IMAGES
![](https://github.com/anandgouda/Anandgouda/blob/master/SAVE_20191209_140347.jpg?raw=true)