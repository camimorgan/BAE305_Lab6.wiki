# Laboratory Report for Lab 6 of BAE305 Spring 2026

# Lab 6 – Moving with Purpose: Sensing and Mobility

By: Evie Hamilton, Cami Morgan, and Grace Benton

Submitted March 9, 2026

# Introduction

The purpose of this lab is to learn how to use an ultrasonic sensor that reads distances, motor drivers, and make a code that can control the ultrasonic sensor and motor drivers individually and have the motors stop depending on a distance that the ultrasonic sensor reads. We also learned how to use an H bridge to run our motors. We were able to get all of our codes to run successfully and demonstrate to our professor that our robot like car met all the criteria, which was that it could move forward, backward, left, right, or stop when the user typed in the proper command, move at varying speeds depending on the user's input, and the motors stopped when an object was 10cm or less in front of the car. 

# Materials

- A Computer running Arduino IDE

- A SparkFun Inventor’s kit

- A RedBoard

- An ultrasonic sensor

- Two motors

- A motor driver

# Methods

Task 1: Using an ultrasonic sensor

Assembly: We built the first circuit in the laboratory manual (Figure 2 in the lab manual). This circuit includes the ultrasonic sensor. We also used the code provided in the lab manual under part 1: we used HC_SR04 for Arduino Uno. https://projecthub.arduino.cc/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-7cabe1

Tests: After building the circuit, we opened the provided code and altered the pin numbers to match our circuit setup. Then, we used a ruler to determine the resolution of the sensing system and determine the precision of the sensor when we moved an object one millimeter closer or farther to the sensor. We used a Serial Monitor (within Arduino IDE) which allowed us to see the printed values for the object's distance from the sensor.

Task 2: Moving the motors

Assembly: We built the second circuit in the laboratory manual (Figure 3 in the lab manual), without including the sliding switch circuit. This circuit includes two motors. We also used the code provided in the lab manual under part 2: we used the code titled SparkFun Inventor’s Kit Circuit 5B - Remote Control Robot. https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot After completing the task of getting the motors to turn at 3 different speeds and to move left, right, forward, or backward, we added the ultrasonic sensor to our circuit and combined the code used in task 1 to instruct the motors to stop spinning once there is an object no 10cm (or less) away from the sensor.  

Tests: After building the circuit, we opened up the provided code and used trial and error to figure out different values to use for our slow, medium, and fast speeds. Next, we initialized a variable called TheSpeed within our loop, which changed the Speed variable from a string to an integer. The Speed variable represents the number the user typed in for their desired speed, after typing in a letter to represent the direction of the motors they desired. This allowed the user to type in any number value for the motor speed, instead of choosing between one of three speed variables. Though we chose values for our slow, medium, and fast speeds (see Results), this gave us more freedom when troubleshooting our code. When testing the left, right, forward, and backward functions for the circuit, we needed to switch the wiring of one of the motors to make sure they were moving correctly (as opposed to changing the - and + values within the code). Next, we added an s variable option for the user to choose from with the direction, or rather function, of the motor they desired. This "s" represents stop. In addition, we combined code from task 1 with this code to power the ultrasonic sensor, commenting out the lines telling the code to continuously output the distance measured by the sensor. We added additional code to tell the motors to stop moving when an object was sensed to be 10cm or less away from the ultrasonic sensor once we added it back into the circuit. 

# Results

Task 1: Using an ultrasonic sensor

The ultrasonic sensor was successfully connected to the RedBoard and programmed to measure the distance to an object using the HC-SR04 sensor. The fully assembled circuit for part 1 is shown in Figure 1 below.

<img width="1054" height="1221" alt="image" src="https://github.com/user-attachments/assets/9b2de87b-8759-4a7e-9fab-34bbd3ea692d" />

_Figure 1: Task 1 Assembled Circuit 1_


**Code 1**

```
// Define the Arduino pin connected to the ultrasonic sensor's trigger pin
const int trigPin = 11;

// Define the Arduino pin connected to the ultrasonic sensor's echo pin
const int echoPin = 12;

// Create variables to store the pulse duration and calculated distance
float duration, distance;

void setup() {

  // Set the trigger pin as an OUTPUT so the Arduino can send a signal to the sensor
  pinMode(trigPin, OUTPUT);

  // Set the echo pin as an INPUT so the Arduino can receive the returning signal
  pinMode(echoPin, INPUT);

  // Start serial communication between the Arduino and computer at 9600 baud
  // This allows distance data to be displayed in the Serial Monitor
  Serial.begin(9600);
}

void loop() {

  // Ensure the trigger pin starts LOW to produce a clean signal
  digitalWrite(trigPin, LOW);

  // Wait 2 microseconds to stabilize the signal
  delayMicroseconds(2);

  // Send a HIGH signal to the trigger pin to start the ultrasonic pulse
  digitalWrite(trigPin, HIGH);

  // Keep the trigger signal HIGH for 10 microseconds
  // This tells the ultrasonic sensor to emit a sound wave
  delayMicroseconds(10);

  // Set the trigger pin back to LOW to end the pulse
  digitalWrite(trigPin, LOW);

  // Measure the time (in microseconds) it takes for the echo pin to go HIGH
  // This represents the time for the sound wave to travel to the object and back
  duration = pulseIn(echoPin, HIGH);

  // Convert the travel time into distance
  // 0.0343 cm/µs is the speed of sound in air
  // Divide by 2 because the sound travels to the object and back
  distance = (duration * 0.0343) / 2;

  // Print the text "Distance: " to the Serial Monitor
  Serial.print("Distance: ");

  // Print the calculated distance value in centimeters
  Serial.println(distance);

  // Wait 100 milliseconds before repeating the measurement
  delay(100);
}
```
The provided code was edited to set trigPin to 11 and echoPin to 12 to match our circuit, shown in Code 1 above. The measured distances were printed in the Arduino Serial Monitor and compared with those measured with a ruler. The sensing system detected distance changes at a tenth of a millimeter, although the readings were not perfectly consistent. When the obstacle was placed at 4 cm from the sensor, the system measured approximately 3.96 cm. When the obstacle was moved 1 mm farther away, the system measured 4.29 cm. As recorded in Table 1. This showed that while the sensor provides readings with high numerical resolution, the actual measurement precision fluctuates slightly.

Table 1: Part 1 Distance Measurement. 
Actual Distance | Measured Distance
-- | --
4.0 cm | 3.96 cm
4.1 cm | 4.29 cm

These measurements indicate that the ultrasonic sensor resolution is one one-hundredth of a centimeter.

Task 2: Moving the motors

The motors were connected to the TB6612FNG motor driver and controlled using Arduino code through serial commands entered in the Arduino Serial Monitor. The fully assembled circuit is shown in Figure 2 below. 

<img width="1114" height="717" alt="image" src="https://github.com/user-attachments/assets/b076bf0b-6831-4f9a-8467-ac1e893e0d9d" />

_Figure 2: Task 2 Assembled Circuit 2_


**Code 2**

```
//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

int switchPin = 7;             //switch to turn the robot on and off

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String Speed;                  //the distance to travel in each direction

const int trigPin = 6;         //define the Arduino pin connected to the ultrasonic sensor trigger pin
const int echoPin = 7;         //define the Arduino pin connected to the ultrasonic sensor echo pin

float duration, distance;      //variables used to store the echo travel time and calculated distance

/********************************************************************************/
void setup()
{
  pinMode(switchPin, INPUT_PULLUP);   //set this as a pullup to sense whether the switch is flipped

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);              //set right motor control pin 1 as an output
  pinMode(AIN2, OUTPUT);              //set right motor control pin 2 as an output
  pinMode(PWMA, OUTPUT);              //set right motor speed control pin as an output

  pinMode(BIN1, OUTPUT);              //set left motor control pin 1 as an output
  pinMode(BIN2, OUTPUT);              //set left motor control pin 2 as an output
  pinMode(PWMB, OUTPUT);              //set left motor speed control pin as an output

  //Serial.begin(9600);           //begin serial communication with the computer

  pinMode(trigPin, OUTPUT);           //set the ultrasonic trigger pin as an output to send sound pulses
  pinMode(echoPin, INPUT);            //set the ultrasonic echo pin as an input to receive returning signal
  Serial.begin(9600);                 //start serial communication at 9600 baud for displaying data in the Serial Monitor

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a speed.");  //display instructions to the user in the Serial Monitor
  Serial.println("f = forward, b = backward, r = turn right, l = turn left, s = stop"); //show valid direction commands
  Serial.println("Example command: f 200"); //give an example command format
  Serial.println("speed options: for slow speed enter 85, for medium speed enter 170, for fast speed enter 255, for stop enter 0"); //explain available speed values
}

/********************************************************************************/
void loop()
{
  digitalWrite(trigPin, LOW);         //ensure the trigger pin starts LOW before sending a pulse
  delayMicroseconds(2);               //wait 2 microseconds to stabilize the signal
  digitalWrite(trigPin, HIGH);        //send a HIGH signal to the trigger pin to start the ultrasonic pulse
  delayMicroseconds(10);              //keep the trigger signal HIGH for 10 microseconds so the sensor emits sound
  digitalWrite(trigPin, LOW);         //set trigger pin LOW to finish the pulse

  duration = pulseIn(echoPin, HIGH);  //measure how long the echo pin stays HIGH (time for sound to travel to object and back)
  distance = (duration*.0343)/2;      //convert travel time into distance using the speed of sound (cm/µs) and divide by 2
  Serial.print("Distance: ");         //print label text to the Serial Monitor
  Serial.println(distance);           //print the calculated distance value in centimeters
  delay(100);                         //wait 100 milliseconds before taking another measurement

  if (distance > 10)                  //check if the detected object is farther than 10 cm away
  {                                   //if the object is far enough, allow the robot to move
    if (Serial.available() > 0)       //check if the user has sent a command through the Serial Monitor
    {
      botDirection = Serial.readStringUntil(' ');       //read the direction command until the first space
      Speed = Serial.readStringUntil(' ');              //read the speed value until the next space
      int TheSpeed = Speed.toInt();                     //convert the speed from a string into an integer value

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);       //print the direction command that was entered
      Serial.print(" ");                //print a space between direction and speed
      Serial.println(Speed.toInt());    //print the numeric speed value

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(TheSpeed);                          //run the right motor forward at the selected speed
        leftMotor(TheSpeed);                           //run the left motor forward at the selected speed
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-TheSpeed);                         //run the right motor backward
        leftMotor(-TheSpeed);                          //run the left motor backward
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-TheSpeed);                          //run the right motor backward
        leftMotor(TheSpeed);                            //run the left motor forward to rotate the robot right
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(TheSpeed);                          //run the right motor forward
        leftMotor(-TheSpeed);                          //run the left motor backward to rotate the robot left
      }
      else if (botDirection == "s")                     //if the entered direction is stop
      {
        rightMotor(0);                                  //stop the right motor
        leftMotor(0);                                   //stop the left motor
      }
    }
  }
  else
  {
    rightMotor(0);                                  //stop the right motor if an object is too close
    leftMotor(0);                                   //stop the left motor if an object is too close
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //apply PWM signal to control right motor speed based on absolute value
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //apply PWM signal to control left motor speed based on absolute value
}
```

The provided code was changed to allow our motors to run off of the three speed levels as shown in Code 2. The system allowed the user to control the robot's direction and speed by typing commands. Three speed levels were implemented based on the user-entered PWM values, as recorded in Table 2 below. The robot successfully responded to commands for forward movement, backward movement, turning right, turning left, and stopping.

Table 2: Task 2 Motor Speed Values
Speed Setting | PWM Value | Result
-- | -- | --
Slow | 85 | Motors moved slowly
Medium | 170 | Moderate movement
Fast | 255 | Maximum motor speed

During testing, the minimum speed required for the motors to begin moving was different for each motor. One motor began moving at a speed value of approximately 25, while the other motor required a speed value closer to 40 before it would rotate. The ultrasonic sensor code was integrated with the motor control program to prevent collisions. The system continuously monitored the distance in front of the robot. When the measured distance was greater than 10 cm, the motors responded normally to user commands. When the sensor detected an object 10 cm or closer, the motors automatically stopped regardless of user input. In testing the car demonstrated that the collision-avoidance feature worked successfully.

# Discussion

Task 1: Using an ultrasonic sensor

After we set up our circuit and code and our ultrasonic sensor started reading distance values, at first glace, we thought the distances were going to be very precise because the values it was giving us were down to a thousandth of a centimeter. However, after moving an obstacle 1 mm in front of the sensor, we noticed that the sensor was definitely not very precise. One time we tried to move the obstacle a millimeter closer to the sensor, and the sensor gave us a slightly larger distance than the original location. 

Task 2: Moving the motors

After plugging in different speeds to try and identify the lowest number that would make the motors move forward, we noticed something interesting. One of our motors moved at a minimum speed of 25 while the other motor didn't move until we typed a speed of 40. I'm not completely sure why this happened. It may be because one of the motors had a better wire connection. Another thing we noticed when trying to code the directions for our motors to spin, was that the way we wired the motors in the circuit can change which way the wheel turns when we tell the wheel to spin. When we first ran our code and told the motors to go forward, even though our "TheSpeed" as seen in code 2 was a positive value for both motors, one motor spun forward and one spun backward. We decided to just switch the order of the red and black wires of the motor going backwards in our circuit. However, we could have also added a negative sign to "TheSpeed" for the motor going backwards, and this would have fixed the issue as well. 

# Conclusion

The takeaways from this lab are that we can control new sensors and the direction and speed of motors with Arduino IDE, and we can also program the distance measuring sensor to stop the motors at a certain distance. We are also getting a little more proficient at coding each time we do it in lab. We originally had trouble converting the speed of the motor from a string to an integer in our code, but we figured it out and this can be seen in Code 2. 
