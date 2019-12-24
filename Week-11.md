This week, all of the members of Havalısan participated in the weekly meeting. We implemented a color sensor called TCS3200 which I found at the weekend. However, it was not an easy job. Eventually, although it is not desirable for our professors we had to assemble them with glue since we did not have tools to mount the vehicle. After mounting the color sensors, it was time to record RGB values read by the sensor. For recording the data, we use the serial monitor of the Arduino. But the brightness of the light affected the results very much. For now, we decided to record the result in the lab. Afterward, we added the code written for this sensor. Fortunately, the code we have written is working. In other words, when the valet senses the color, it was heading to the right if the painted paper is on its right and vice versa. Here I wanted to add the code for reading RGB values that I found.
// TCS230 or TCS3200 pins wiring to Arduino
#define S0 4
#define S1 5
#define S2 6
#define S3 7
#define sensorOut 8
// Stores frequency read by the photodiodes
int redFrequency = 0;
int greenFrequency = 0;
int blueFrequency = 0;
void setup() {
  // Setting the outputs
  pinMode(S0, OUTPUT);
  pinMode(S1, OUTPUT);
  pinMode(S2, OUTPUT);
  pinMode(S3, OUTPUT);
 // Setting the sensorOut as an input
  pinMode(sensorOut, INPUT);
 // Setting frequency scaling to 20%
  digitalWrite(S0,HIGH);
  digitalWrite(S1,LOW);
   // Begins serial communication 
  Serial.begin(9600);
}
void loop() {
  // Setting RED (R) filtered photodiodes to be read
  digitalWrite(S2,LOW);
  digitalWrite(S3,LOW);
  
  // Reading the output frequency
  redFrequency = pulseIn(sensorOut, LOW);
  
   // Printing the RED (R) value
  Serial.print("R = ");
  Serial.print(redFrequency);
  delay(100);
  // Setting GREEN (G) filtered photodiodes to be read
  digitalWrite(S2,HIGH);
  digitalWrite(S3,HIGH);
  // Reading the output frequency
  greenFrequency = pulseIn(sensorOut, LOW);
  // Printing the GREEN (G) value  
  Serial.print(" G = ");
  Serial.print(greenFrequency);
  delay(100);
 // Setting BLUE (B) filtered photodiodes to be read
  digitalWrite(S2,LOW);
  digitalWrite(S3,HIGH)
// Reading the output frequency
  blueFrequency = pulseIn(sensorOut, LOW);
  // Printing the BLUE (B) value 
  Serial.print(" B = ");
  Serial.println(blueFrequency);
  delay(100);
}
