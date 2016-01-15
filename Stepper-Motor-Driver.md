![](http://www.geeetech.com/wiki/images/thumb/9/98/A4988_5.jpg/750px-A4988_5.jpg)


Blue = 2B
Red = 2A
Green = 1A
Black = 1B

(8 VMOT & 7 GND) connects to motor supply voltage of (8-35V)

200 Steps per Revolution (1.8 deg per step)

Code: 
int dirPin = 8;  
int stepperPin = 7;  
void setup() {  
 pinMode(dirPin, OUTPUT);  
 pinMode(stepperPin, OUTPUT);  
}  
 void step(boolean dir,int steps){  
 digitalWrite(dirPin,dir);  
 delay(50);  
 for(int i=0;i<steps;i++){  
   digitalWrite(stepperPin, HIGH);  
   delayMicroseconds(800);  
   digitalWrite(stepperPin, LOW);  
   delayMicroseconds(800);  
 }  
}  
void loop(){  
//true = anti  
 step(true,1600);  
 delay(500);  
 step(false,1600*5);  
 delay(500);  
}  