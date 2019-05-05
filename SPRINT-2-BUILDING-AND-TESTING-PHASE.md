# SUBSYSTEM NAME:- DRAWING AND STORAGE UNIT
## FABRICATION PLAN:-
## INTERACTION ASPECT DETAILS:-
##  PROGRAM:-

// define números de pinos do driver no arduino
#include<Servo.h>
  Servo myservo
  const int stepPina = 3;
  const int dirPina = 4;
  const int stepPinb = 6;
  const int dirPinb = 7;
  int pos=0;
  int x=0;
  int y=0;
  int z=0;
  int p=1000;
  int q=700;
  int s=920;
  int t=620;
void setup ()
 {
// Define os dois pinos como Saídas
myservo.attach(10);
pinMode (stepPina, OUTPUT);
pinMode (dirPina, OUTPUT);
pinMode (stepPinb, OUTPUT);
pinMode (dirPinb, OUTPUT);
}     
void loop()
 {
// permite que o motor se mova em uma direção particular
  for(; y < 3; y++)
  {
   digitalWrite(dirPina, HIGH);
{  int r;
     for(z=0; z <r; z++)
     {
      digitalWrite(stepPina,HIGH);
      delayMicroseconds(50);
      digitalWrite(stepPina,LOW);
      delayMicroseconds(50);
      delay(10);

     }
     r=0;
      r=r+40; 
}
digitalWrite(dirPinb, HIGH);
{  
  int u;
     for(z=0; z <u; z++)
     {
      digitalWrite(stepPinb,HIGH);
      delayMicroseconds(50);
      digitalWrite(stepPinb,LOW);
      delayMicroseconds(50);
      delay(10);

     }
      u=0;
      u=u+40; 
}
  for (pos =180; pos >= 40; pos -= 1) 
  { // goes from 180 degrees to 0 degrees
    myservo.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);
    }
  digitalWrite(dirPina, HIGH);
{
   for(x = 0; x <p; x++)
     {
      digitalWrite(stepPina,HIGH);
      delayMicroseconds(50);
      digitalWrite(stepPina,LOW);
      delayMicroseconds(50);
      delay(10);
      }
     p=p-200;
}
 digitalWrite(dirPinb, HIGH);
{ 
     for(x = 0; x < q; x++)
     {
      digitalWrite(stepPinb,HIGH);
      delayMicroseconds(50);
      digitalWrite(stepPinb,LOW);
      delayMicroseconds(50);
      delay(10);
      }
       q=q-140;
}
digitalWrite(dirPina, LOW);
   {
   
    for(x = 0; x <s; x++)
     {
      digitalWrite(stepPina,HIGH);
      delayMicroseconds(50);
      digitalWrite(stepPina,LOW);
      delayMicroseconds(50);
      delay(10);

     }
      s=s-180;
}
 digitalWrite(dirPinb, LOW);
{
     for(x = 0; x <t; x++)
     {
      digitalWrite(stepPinb,HIGH);
      delayMicroseconds(50);

      digitalWrite(stepPinb,LOW);
      delayMicroseconds(50);
      delay(10);
      }
      t=t-120; 
}
for (pos =40; pos <=180; pos += 1) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    myservo.write(pos);              // tell servo to go to position in variable 'pos'

    
    delay(15);                       // waits 15ms for the servo to reach the position
  }
}exit(0);

}

## BUILT SUBSYSTEM PHOTO:-

# TESTING PHASE
## DATE OF TESTING:-
Functions|Planed input for the function|Test procedure for checking function|Expected output for the function|Actual output after testing|Result
-|-|-|-|-|-