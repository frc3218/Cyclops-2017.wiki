# [OI.java](https://github.com/frc3218/Cyclops-2017/blob/master/src/org/usfirst/frc/team3218/robot/OI.java)
***

OI stands for _**O**perator **I**nterface_. This class is used to map buttons to joysticks, which in turn allows us to map specific commands to execute when buttons are pressed, held, or released.

***

To initialize a joystick, we use the following code
```java
public static Joystick stick = new Joystick(0);
```
This initializes a `Joystick` object and assigns it to the variable `stick`. The 0 comes from the USB port that the physical joystick is plugged in to. You can find the port number you need in the FRC Driver Console.

Now that we've got a joystick initialized, we want to assign buttons to it. We can do that by doing the following
```java
public static Button button1 = new JoystickButton(stick, 1);
```
This piece of code will assign the button with an index of 1 from our `stick` object to a Button object we've named `button1`. Note that the button index will change depending on which type of controller you use. So far we've managed to use a joystick, bongo drums, and a guitar hero controller. If it has a USB it's probably usable. 

We now have a `Button` object that we can assign commands to in the `OI` method. However, we first need to create a new command.