### BeagleCode
Contains two subprojects, libBeagleUtil and SailbotBrain. Both target
the Beaglebone Black (BBB), at present requiring ARM GCC 4.7 (gnueabi**hf**).

libBeagleUtil is largely unfinished and the only working code is related to serial IO.
In the future this can (and should) be merged with SailbotBrain.

SailbotBrain is an application intended to be started at boot on the BBB, and executes
the autonomous sailing algorithm when activated by the controller.

### HardwareController
Arduino-based code for the hand-held controller. Missing proper build system at present.

### MotorController
Arduino-based code for the motor controller board.

### RTuinOS
[RTuinOS](https://github.com/PeterVranken/RTuinOS) is a real-time operating system targeting the ATmega2560.

The sailbot application lives in RTuinOS/code/applications/sailbot. RTuinOS ships with its own makefile and doesn't
require CMake - see RTuinOS/readMe.txt and the output of RTuinOS make for build instructions.