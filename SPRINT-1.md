# 1} SUB-SYSTEM NAME:
  BASE

# 2}FABRICATION PLAN:
The fabrication of this sub-system involves the usuage of 4 dc motors which are operated through 2 channel relay module.It is made up of foam sheet of 10mm thickness.

# 3}PROGRAM:
void setup() {

Serial.begin(9600);

pinMode(7,OUTPUT);

pinMode(8,OUTPUT);

pinMode(9,OUTPUT);

pinMode(11,OUTPUT);

}

void loop()

{

digitalWrite(7,HIGH);

digitalWrite(8,HIGH);

digitalWrite(9,HIGH);

digitalWrite(11,HIGH);

delay (3000);

digitalWrite(7,HIGH);

digitalWrite(8,LOW);

digitalWrite(9,HIGH);

digitalWrite(11,LOW);

delay(3000);

digitalWrite(7,LOW);

digitalWrite(8,HIGH);

digitalWrite(9,LOW);

digitalWrite(11,HIGH);

delay(3000);

digitalWrite(7,LOW);

digitalWrite(8,LOW);

digitalWrite(9,LOW);

digitalWrite(11,LOW);

delay(3000);
}

IMAGE
![](https://github.com/anandgouda/Anandgouda/blob/master/SAVE_20191209_140419.jpg?raw=true)