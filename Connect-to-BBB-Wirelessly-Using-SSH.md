## Connect to BBB Wirelessly Using SSH (OSX/Windows/Linux)

At first launch, connect to the wireless network the BeagleBone creates (```BeagleBoneXXXX``` or munSailBot-BBB if configured)

__Windows & OSX Users__ Follow steps 1 & 2 seen here http://beagleboard.org/getting-started and then navigate to 192.168.0.1 in your browser. If a Beaglebone starter page appears, you can SSH to the Beaglebone by entering ```ssh root@192.168.0.1``` in your terminal, or using an SSH-ready software like Cyberduck or WinSCP.

__Linux Users__ ```ssh root@192.168.0.1``` with Beaglebone connected via USB.

After completing the "General Build Instructions" steps, you will have a file called "SailbotBrain" in your bin folder - drop this into the home folder of your Beaglebone using a GUI (Cyberduck/WinSCP) or using the terminal command ```scp [path to SailbotBrain folder]/SailbotBrain root@192.168.0.1:~/SailbotBrain```. The file in this folder named "SailbotBrain" will execute when the BBB is powered on.
