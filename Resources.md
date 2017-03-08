<p>We went into this project without all the knowledge needed to succeed. Below is a list of resources and references we used or found helpful in building our pancake printer.</p>

<p>

<h2>Stepper Motors</h2>
Stepper motors are incredibly versatile and even a basic understanding will help you create better projects in the future.
The basic idea is that there are two opposed electromagnetic coils that when cycled on and off in order cause the motor to take one step. By stepping quickly and repeated we can make the motor spin a specific distance without the need for an encoder.
https://en.wikipedia.org/wiki/Stepper_motor

<h2>Motor Controller</h2>
The motor controllers allow us to abstract away some of the finer functions of the motor. Now instead of worrying about coils we can just tell the motor to take a step. Setting the step pin high moves the motor one step, then cycling off and on again moves another step. The controller also handles the direction of the motors with one direction pin can be set HIGH (forward) or LOW (reverse).

In addition to simplifying the operation of the motors, the controllers also allow us to power the motors seperatley from the Arduino. Although it is possible to run the motors through the Arduino directly, we would be limited to the maximum power output of the Arduinio and risk frying the board. By using the controllers we can use the Arduino to controll the logic and rotation of the motors, but power them from an outside source. This way we can drive the motors with more power than the Arduino caould provide on its own.

We used this Instuctable as an example wiring setup and basic code to test the motors and controllers.
http://www.instructables.com/id/Drive-a-Stepper-Motor-with-an-Arduino-and-a-A4988-/

<h2>SD Card</h2>
Arduinio has a very simple SD library that we used for this project to handle the transfer of data from the computer to the microcontroller. Although direction communication is possible (for example via USB), we found that this was much simpler.
https://www.arduino.cc/en/Reference/SD

</p>