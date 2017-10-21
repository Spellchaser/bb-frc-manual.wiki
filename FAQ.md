## Can I work with my friends?
They'll become your friends :) but we'll try to accommodate

## What if I don't know anything?
You have great ideas, trust yourself! Our mentors are here to help and teach you anything you need.

## When do I have to submit my robot?
The final day at lunch!

## What is the competition and rules?
Be patient my child.

## Why is this red?
Red wiring traditionally means power. 

## Why is this black?
Black wiring traditionally means ground. 

## Why is the motor supplied -1 or +1?
If you put power +1, it turns one way. When you reverse it and put power -1, it turns the opposite way!

# Day 1
## Question 1: Why do I get an undefined variable error about gamepad?
Answer: The snippet code is only part of the solution. It assumes you have defined a Joystick as a member variable in class TestRobot. Add the following below class TestRobot:

`private Joystick gamepad = new Joystick(0);`

## Question 2: Why won't my Controller move the motors?

Answer: You need to continuously loop to check input of the controller and supply output to the motors. Modify operatorControl to include a while-loop. It would be something like:
```
private operatorControl() {
   while(isOperatorControl()) {
      // teleop code here probably something with gamepad :)
   }
}
```

## Question 3: Why can't I connect to my raspberry pi anymore? I don't see it on my wireless network list.

Answer: Most likely the batteries are dying. Replace the batteries in your battery pack. Check with the volt meter.
