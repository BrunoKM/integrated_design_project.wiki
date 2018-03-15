# Overall Strategy Flowchart
![Flow Chart](https://github.com/BrunoKM/integrated_design_project/blob/master/design_files/flowwy_chart.png)

# Software components overview:
The software for executing the task will be split between the following files:

## execute_task.cpp
The file containing the **main** function. Here, the overall strategy for the execution sequence is laid out by interacting with the high level interface of the **Robot** class.

## restart_execution.cpp
A separate file to **execute_task.cpp** containing a **main** function. Reads from a savefile the time at the start of task execution, delivery zone, number of baskets already delivered and the basket composition.

## Robot.cpp
Defines the class **Robot** which holds several parameters for the robot such as position, basket composition, e.t.c. , and defines high-level methods to provide an interface for executing general tasks such as moving from A to B, or dropping eggs off.

### class **Robot**:
##### Data members:

* string **position**[2] - Array holding the current position information. It holds two characters corresponding to the two junctions that the robot is currently in-between. To see which character corresponds to which junction, see the picture at the end of this section.

* int **direction** - Rough direction the robot is facing. Can be _0_, _90_, _180_, _270_. Directions defined in the picture below (clockwise).

* Eggs **recycling_eggs** - the recycling eggs combination on the robot. The Eggs class is defined later on in this section.

* Eggs **delivery_eggs** - the delivery eggs combination on the robot.

* int **baskets_delivered** - number of baskets delivered.

* string **delivery_zone** - either "d1" or "d2".

* Reservoir **reservoir**

* Scoop **scoop**

* LEDs **leds**

* Line_Following **line_following**

##### Public Methods:

* void **input_restart_parameters**(int baskets_delivered, string delivery_zone) -- Allows for key parameters to be reentered post-restart.

* void **move**(string a, string b) - General method for moving between two points on the map, _a_ and _b_. Only certain combinations of _a_ and _b_ are allowed, and internally move uses a switch statement to execute the right procedure. Internally refers to the _follow_line_ function. Recursively calls itself for certain routes. E.g. _i_ to _k_ would call move(_i_, _j_) and then move(_j_, _k_).

* void **align_for_pickup**() - Assuming the vehicle is at the junction next to the collection point, align the vehicle for pick up by calling follow_line_reverse().

* void **pick_up_eggs**(int num_to_recycle) - Pick up and segregate all eggs of the right size until the 4 required for the basket combination are in the vehicle, and keep taking eggs until num_to_recycle eggs are in the recycling bin. Calls private methods sort_egg(), scoop(), send_tabletop_instruction(), update_onboard_eggs(). Send the tabletop instructions before sorting the egg so that the table can turn while the egg is being sorted internally.

* void **pick_up_all_eggs**() - Wrapper for pick_up_eggs(_num all eggs_ - 4), i.e. recycle all eggs.

* void **deliver_basket**() - Turn by a pre-calibrated angle to the correct basket (dependent of **baskets_delivered**). Call reservoir.dispose_delivery_eggs().

* void **recycle_eggs**() - Align

##### Private Methods:

* void **scoop**() - Activate the scooping actuator

* int **sort_egg**(bool large_egg) - Detect the colour of the egg by calling **classify_egg**(large_egg). Move the motors to put the egg in the right reservoir. Parameter large_egg is either _false_ if the egg is known to be small, or _true_ if the egg is known to be large. It is assumed that the size of the egg will be known at all times due to the position instructions to the tabletop. Calls update_onboard_eggs(Egg egg, int reservoir)
   * Returns 1 for egg sorted into delivery reservoir and 0 for egg sorted into recycling.

* Egg **classify_egg**(bool large_egg) - Use the IR sensor and diode to classify the egg

* void **update_onboard_eggs**(Egg egg, int reservoir) - Updates the **delivery_eggs** and **recycling_eggs** parameters of the object. Updates the LEDs displaying the composition.

### struct Egg:
##### Data Members:
* int **size** - 1 for large, 0 for small
* char **colour** - 'b' for blue, 'p' for pink and 'y' for yellow.

### class Eggs:
##### Data Members:
* vector <Egg> **eggs**
##### Public Methods:
* void add_egg(Egg egg)
* void clear() - Clears all the eggs, i.e. no eggs in the *eggs* vector.

## Components.cpp
Defines several classes for each major component of the Robot which offer methods that hide the implementation of the tasks each of the components is expected to execute.

### class LEDs:
##### Data Members:
* const int **address**
##### Public Methods:
* void **reset**() - Turns all LEDs off
* void **update_leds**(Egg egg) - Update the output LEDs to encode the egg being detected.

### class Scoop:
* const int **address** - the pin address of the scoop actuator
##### Public Methods
* void **scoop**()

### class Reservoir:
* const int **left_switch_address**
* const int **right_switch_address**
##### Public Methods:
* void **put_egg_into_delivery**() - Rotate the reservoir to put the egg into delivery sub-reservoir and return to starting position.
* void **put_egg_into_recycling**()- Rotate the reservoir to put the egg into recycling sub-reservoir and return to starting position.
* void **dispose_delivery**() - Rotate to let out the delivery eggs and rotate back to starting position.
* void **dispose_recycling**() - Rotate to let out the recycling eggs and rotate back to starting position.
* void **return_to_starting**(char which_side) - Returns to starting position either from left (which_side='l') or from the right (which_side='r').


## Motor.cpp
* int **motor_command_code** - (check if actually int?) The command code for this motor; to be used instead of MOTOR_1_GO in rlink.command(MOTOR_1_GO).

* float **speed_calibration_factor** - if required, assume both motors have a linear _speed_ vs. _speed_command_ relationship, and specify a constant calibration factor so that the ratio of the calibration factors is the ratio of the slopes of the two slop curves for the two motors. Set equal to 1 if calibration hasn't been performed.

* float **acceleration_calibration_factor** - as above but for the speed ramp of the motors.

* float **orientation** - set equal to 1 if motor mounted the 'right' way around; set equal to -1 if the 'wrong' way around. If -1 make every commanded speed reverse direction.
### class Driving_Motor:

##### Public Methods:
* void **drive_forward**(float speed) - Make the motor drive at a desired speed, where _speed_ is in the range [0, 1.0]. This allows for calibrated mapping to 'command speeds' instructions send to the motor.
* void **drive_backward**(float speed) - Make the motor drive at a desired speed in the reverse direction, where _speed_ is in the range [0, 1.0].
* void **set_ramp**(float ramp) - Set the acceleration of the motor. Again, _ramp_ is in the range [0, 1.0]

## line_following.cpp
Algorithms for line_following, turns, e.t.c.

### class Line_Following
##### Data Members:
* Driving_Motor **left_motor**
* Driving_Motor **right_motor**
* float **current_speed**
* float **current_ramp**
* char **direction** - line-following either forwards 'f' or backwards 'b'
* char **back_last_to_the** - either 'l' or 'r'. If the last reading other than 00 from the rear line-following sensors was with the rear being to the left of the line, **back_last_to_the** equals 'l'. Otherwise, equals 'r'.
* char **front_last_to_the** - either 'l' or 'r'. If the last reading other than 00 from the front sensors was with the rear being to the left of the line, **back_last_to_the** equals 'l'. Otherwise, equals 'r'.

##### Public Methods:
* void **follow_line**(float speed, float ramp, int num_intersections_to_ignore, bool keep_driving_after_last) - follow the line until certain number of intersections have been crossed.
   * int **num_intersections_to_ignore** - integer number of intersection to pass over. For example, to stop at the nearest intersection set **num_intersections_to_ignore** = 0.
   * bool keep_driving_after_last - whether to stop the motors when the final intersection is reached. Stopping might not be desirable as it would be a waste of time, and calling some other method for aligning with the intersection might be preferable.
   * Internally keeps track of the time for which the direction-leading sensors have been returning 00 using the stopwatch class. This allows for reversing for this amount of time if the robot has been lost.

* void **align_with_intersection**() - keep on driving for a pre-calibrated until the drive axis is over the intersection and stop.
* void **turn**(int degrees) - activate the motors in opposite directions to turn by 90, 180, -90 or -180 degrees (clockwise), until the line-following sensor 'hits' the desired line.
* void **follow_line_reverse**(float speed, float ramp)
Private methods:
* int **is_on_the_line**() - if the **follow_line** function has been getting 00 readings from the direction-leading sensors for a while, call this function to check that the robot is on the line. Return 1 if true, 0 if false, and 2 if an intersection has been encountered during this procedure.

* int **wiggle_to_line**() - Called after **is_on_the_line**() returns 0 in the **follow_line** function, and the motors are stopped. Wiggle the robot more significantly to find the line. Start the wiggle in the direction of **front_last_to_the** or **back_last_to_the** depending on the driving **direction** of the line following at this instance. Return 1 if successful, 0 if failed. If no line found, return to the original orientation approximately.

* int **reiterate_in_reverse**(float reiterate_for) - Drive in the opposite direction until the direction-leading sensors detect the line again. Do this for **reiterate_for** amount of time. Return 1 if successful. If not line found, return 0 so that follow_line can restart.

### class Line_Sensor_Reading:
* int **sensor_reading** - 8 bits of the sensor reading.
##### Public Method:
* int **front_left**() - 1 or 0, the reading of the front left sensor.
* int **front_right**() - as before.
* int **back_left**() - as before.
* int **back_right**() - as before.

### class Line_Sensors
##### Data Members:
* int **address**

##### Public Methods:
* Line_Sensor_Reading read_sensor_input() - Read the sensor input and return a Line_Sensor_Reading

# BoM
| **File**      | **Classes**   | **Est. Line of Code**  |
| ------------- |:-------------:| -----:|
| execute_task.cpp      | 0| 200 |
| restart_execution.cpp     | 0      |   250 |
| Robot.cpp | 3      |    1200 |
|Components.cpp	|4	|400|
|Motors.cpp	|1	|200|
|Line_Following.cpp	|2	|600|
|Components.h	|-	|50|
|Motors.h	|-	|50|
|line_following.h	|-	|50|
|Robot.h	|-	|100|
| |	**Sum:** |	3100|

## I2C I/O
    Note: I2C addresses can be set using jumper caps.
PCB1 and PCB2 have distinct addresses.
### PCB1:
* Bit 0 - 3 : Line following sensor readings (**read only**)
* Bit 4: Scoop Actuator
* Bit 4 : IR LED for beacon communication (**write only**)
* Bit 5 : IR Phototransistor for beacon communication (**read only**)
* Bit 6 : 7 - unused


PCB1
Bit 0-3 Line following (READ)
Bit 4 scoop actuator (WRITE)

PCB2
Bit 0-1 Contact flip flops (READ)
Bit 2-3 Contact flip flops reset (WRITE)
Bit 4-5 Debouncing switches front back (READ)
Bit 6-7 LEDS for signalling detected colour and size (WRITE)


PIC - address 2

ADC0 infrared
ADC1-2 ldrs


### PCB2: 
* Bit 0 - 1 : Persistent microswitches; stay **ON** after microswitch triggered, have to be reset by software (**read and write**).
* Bit 2 - 4 : Instantaneous microswitches; do not have to be reset in software (**read only**).
* Bit 5 : Scoop actuator control (**write only**)
* Bit 6 - 7 : LEDs to signal colour detection (**write only**)

## Analog I/O:
* ADC 4 : LDR (Light Dependent Resistor) for colour classification.
* ADC 0 : LDR (Light Dependent Resistor) for colour classification.

## Motors:
* MOTOR_1 - Left driving motor.
* MOTOR_2 - Right driving motor.
* MOTOR_0 - Reservoir motor.
# Map Layout
![Table Map](https://github.com/BrunoKM/integrated_design_project/blob/master/design_files/software_map.png)
In order to allow for the type used in switch statements (integral values), the following changes have been made to the naming of the areas of the map.
* d1 -> d
* d2 -> e
* d3 -> f
* c2 -> c

# Egg type indication
The type of the egg detected by the colour sensor is indicated by 2 LEDs. The following table shows how the egg types are encoded.

| **Colour**      | **Size**   | **LED 1 state** | **LED 2 state**  |**Blink**  |
| ------------- |:-------------:| -----:|----------:|----------:|
| Blue (b)| Small (0) | 1  | 0 | _ |
| Yellow (y)| Small (0) | 0 | 1 | _ |
| Pink (p)| Large (1) | 1 | 0 | Blink Twice |
| Yellow (y)| Large (1) | 0 | 1 | Blink Twice |

# Demonstration Tasks:
1. Starting from the starting zone _s_ with the robot pointing in the direction _0°_ follow the line until the intersection _i_. Turn by 90° to the left, and follow the line until intersection _j_. Stop with the drive axis over the intersection _j_ facing the _270°_ direction.
2. Starting with the robot's driving axis over the _j_ intersection and with the robot facing the _270°_ direction, turn by 90° to the left and realign with the line. Reverse to the collection point and stop with the collecting part of the robot (if using test chassis, this point will be marked with a marker) just under the foremost turntable egg opening (within ±1cm distance).
3. Starting with robot's driving axis over the _j_ intersection and with the robot facing the _270°_ direction, go straight forward and follow the line. Follow the curve until it ends and 'blindly' go straight until the next line. Realign with it in the _270°_ direction and follow it until the _l_ intersection. Stop with the drive axis over the intersection _l_ facing the _270°_ direction.

## Tests Currently Passed:
* Contact Flip Flops
*/ Microswitch Input
*/ Motor Order
*/ Starting beacon code
*/ Colour detection (LED needs fixing)

## Things to do for Mechanical:
* Extend the rear line sensors with washers
* Move all the line sensors to the outside of the line.
* Tighten the microcontroller to the chassis (it's super unstable rn)
* Tighten the wheels so that they don't fall off.
* Mount the starting beacon code diode.
* Scoop still too low, needs more cutting
* Our motors sometimes make beautiful sound of switching gears without a clutch. Would be good to figure out why.
