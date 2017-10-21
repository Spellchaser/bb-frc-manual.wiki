# Workshop Robot Runbook/Instructions
## Getting Started
### Overview
Each workshop robot is controlled by a Raspberry Pi and robot control board. This is a standalone system and allows for users to connect motors, sensors and outputs in order to build a working, programmable robot.

Each robot broadcasts a private wireless network that allows users to connect to the robot and interact with it.
The system is designed to be powered off 4 AA batteries.

### Good Practices
Keep only three batteries in the holder when not in use. This avoids the red and black wires crossing which is **very bad**
![](https://raw.githubusercontent.com/Spellchaser/bb-frc-manual/master/images/IMG_20171020_165816.jpg)

### Basic Wiring
The bare minimum configuration for the robot is the Raspberry Pi + Controller board, and a 4x AA battery pack. The battery pack provides power for the motors and the electronics. The battery pack should be connected to the
screw terminals marked PWR (red wire) and GND (black wire).

THIS IS A CHEAT SHEET. Students should have access to the datasheets and learn how to read them to figure out what ports to connect to!
![Lefty Loosy Righty Tighty](https://raw.githubusercontent.com/Spellchaser/bb-frc-manual/master/images/IMG_20171020_165859.jpg)
![Power connected properly](https://raw.githubusercontent.com/Spellchaser/bb-frc-manual/master/images/IMG_20171020_170007.jpg)
Up to 2 motors can be connected to the robot, and these can be wired up to the ports marked M1 and M2.
![Motors Wired Up](https://raw.githubusercontent.com/Spellchaser/bb-frc-manual/master/images/IMG_20171020_175208.jpg)

### Power
The robot control board has a small slide switch next to the micro USB port. Slide the switch AWAY from the USB port to turn the robot on. A blue LED will come on indicating that the board is powered correctly.
![](https://raw.githubusercontent.com/Spellchaser/bb-frc-manual/master/images/received_10213037971177509.jpeg)
![](https://raw.githubusercontent.com/Spellchaser/bb-frc-manual/master/images/IMG_20171020_170035.jpg)

### Connecting to the robot

Identify the robot you are working with. There should be a label on the board that indicates the robot's name. This is usually the name of a cheese. Just because.

Once the robot has been identified and powered on, wait a minute and see if you can find a wifi network with the name of the robot, appended with "-bot". For example, if you are working with the robot named "pecorino" (mmm
cheese), you should be able to see a wifi network called "pecorino-bot".

Select that network, and when prompted for a password, enter cheesebot. If all goes well, you should be connected to the robot. Ignore any warnings about limited connectivity.

### Launching the IDE
Using the Chrome web browser, visit http://192.168.42.1:3000. A web page should then appear, with a set of buttons on top, a text editor on the left and a series of tabs on the right. This is the editor you will use to write code
for the robot.

### Using the IDE
Most of the time will be spent on the left pane, which is the code editor view. The robot is programmed in Java, in a similar style to how regular FRC robots are programmed, using wpilibJ. There is only a single file, TestRobot.java,
that exposes a single class `TestRobot`. All edits will be made in this file.

On the right are 4 tabs. The Output tab provides messages from the system when compiling your code. The Console tab provides messages from the robot when it is running. Any calls to `System.out.println` will show up here. For
both of these tabs, you can press the Clear button to clear out existing messages.

The Reference tab provides useful method calls for writing robot programs. The Snippets tab contains a set of useful code snippets that can be copied into the text editor, as well as usage instructions.

On the bottom of the screen are 3 groups of text. The first group, labeled client ID, is an indicator of what the server knows you as. Some of the names are hilarious. The second group will be green and have the word "Connected"
in it if you are connected to the robot, and you are first in line for running your code. If it is red and says "Disconnected", the robot is offline. If it says "You are #X in the queue", it means that you'll have to wait your turn before you can run your code on the robot. The final group indicates if a gamepad or joystick has been connected. The system currently only supports 1 joystick/gamepad.

Finally, at the top of the screen is a toolbar. The "Compile and Run" button will attempt to build a robot application using the code you wrote, and start it. If there are any compilation errors, or errors while running the program,
they will appear in the Output tab. Once an application is running, the "Stop App" button can be used to terminate it. When you are done playing with the robot, press "Give up position" to let the next person in line have a go.
You will automatically be put at the back of the line.

There are also indicators and selectors for setting the different modes on the robots, and these will be covered in the next section.

### Running your program
Once you have written your program, press "Compile and Run". Whenever it is done building, the Console tab should automatically select itself, and you should see some text there that indicate the status of the robot program.
The robot will always start in disabled mode, and the current mode is visible in the toolbar. Pressing any of the mode buttons in the toolbar (disable, teleop, autonomous) will automatically switch the robot to that mode, and
execute the appropriate code block in your program.

Any output from the robot (via `System.out.println`) will automatically appear in the Console tab. When you are done testing your program, press the "Stop App" button to kill the program.

### Using a joystick/gamepad
If you want to use a joystick, make sure the IDE is in focus before you plug it in. Once plugged in, press a button or move a stick around to make sure Chrome detects it. If all goes well, the Gamepad Conencted message should
appear on the bottom, in green.

Also make sure it's turned on!
https://raw.githubusercontent.com/Spellchaser/bb-frc-manual/master/images/received_10213037973097557.jpeg

### Some guidance for new mentors
The robot code is based off wpilib, and a good reference is https://wpilib.screenstepslive.com/s/currentCS/m/java As a note, we use the SampleRobot template.

The robot code is structured as a set of methods, that get run whenever a robot is in a specified state. For example, the protected void autonomous() function gets run whenever the robot ENTERS the autonomous state.
Note that these functions don't automatically loop, and as such, will run the code within them exactly once, until the mode is entered in again. Put more simply, the following code:
```
protected void autonomous() {
    System.out.println("I am in autonomous");
}
```
will print out "I am in autonomous" once when the robot mode is switched to autonomous. If the robot is switched to another mode, and back to autonomous, the message will get printed again.

It is thus common to wrap most logic in a loop! Robots tend to like a loop that involves sensing, acting, sensing, acting, etc. This is the sense-act loop. For example, in teleop mode, a useful sense-act loop might be to:

Sense: read joystick inputs Act: Power the motors appropriately Repeat

So, an example of this in code would be:

```
protected void operatorControl() {
    // Fairly standard way to keep looping while in operator control mode
    while(isOperatorControl()) {
        // SENSE
        double moveVal = gamepad.getRawAxis(1); // left stick on game pad, y-axis
        double turnVal = gamepad.getRawAxis(2); // right stick, x-axis

       // ACT
       drivetrain.arcadeDrive(moveVal, turnVal);
    }
}
```

Similarly, in autonomous, we can do:
```
protected void autonomous() {
    while (isAutonomous()) {
        //SENSE
        // Read in some data
        double move = getMoveValue();
        double turn = getTurnValue();

        //ACT
        drivetrain.arcadeDrive(move, turn);
    }
}
```
In summary, for new mentors, read the docs on screenstepslive

## Potential Problems and Solutions

* **Robot does not power on**

Ensure that the power cables from the battery pack are installed correctly. Red to PWR and black to GND

* **No Wifi network found**

Ensure that the SD card is firmly in the Raspberry Pi. Power cycle the robot. If this still does not fix the issue, swap out for a new raspberry pi, and mark this one as "damaged".

* **Cannot connect to wifi network**

Ensure you have the correct password (cheesebot). If that fails, power cycle both robot and laptop. Try again. If it still fails, swap out for a new raspberry pi.

* **IDE does not load** 

Ensure you are hitting http://192.168.42.1:3000

* **Status bar suddenly says "Server Disconnected"** 

The server application has crashed. It should revive itself after 10 seconds. If after waiting 10-15 seconds, you still do not get a "Connected" or "#X in line" message in the status bar, save your work (select all, copy, paste into notepad), power cycle the robot, and close the tab with the editor. When the robot starts up again, paste your saved work back in.

* **Gamepad not connected** 

Try disconnecting and reconnecting the joystick, followed by pressing a button. If that does not fix it, there could be a problem with your gamepad. Try another one. If that still does not work, try restarting your computer. This also seems to be an issue on Chrome on Windows computers...

* **Console spew about joystick axis not found Stop the running application.**

Copy and paste the code somewhere safe. Refresh the page, and paste the code back into the editor. Compile and Run again. It should fix itself.

* **Robot not moving at all** 

Check if your code actually manipulates the `drivetrain` object. If it does, and nothing is happening, check that your motor connections are correct, and that you are writing to ports 0 and 1.

* **Robot turning the wrong direction** 

Figure out which motor is flipped, and either swap the wiring for that motor port, or uncomment the line in robot code that flips the appropriate motor.