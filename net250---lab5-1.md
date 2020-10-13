Part 1: Restore a Switch to Factory Default

This is a partner lab - but each student will configure their own switch.

1. Working with your partner, get 2 Cisco 3750 Switches

2. Connect one of the switches using the console to a lab workstation - this is Student 1's switch.

3. Consult your Tech Journal to connect to the switch using minicom in the terminal

4. Power off the switch while still connected to the console and minicom.  (Just pull the plug!)

5. Hold the "mode" button and power on the switch (plug it in)

6. After about 15 seconds you should see output similar to:

The system has been interrupted prior to initializing the
flash filesystem.  The following commands will initialize
the flash filesystem, and finish loading the operating
system software:
flash_init
load_helper
boot
switch:


7. You are now in recovery mode.  You will need to mount "flash" so you can work with the config files

type the command "flash_init"  - this will initialize (aka mount) the flash file system
8. Once initialized, you should be able to use "dir flash:" to see the contents of flash

9. From here, you can delete the configuration (config.text) and the vlan database (vlan.dat) using the following commands:

del flash:config.text
del flash:vlan.dat
NOTE: on Catalyst Switches, these are synched with the configuration files in NVRAM - deleting them here will cause the switch to boot without a startup-config.  So it will boot to the factory-fresh default config
10. Type "boot" and the switch will boot to it's factory fresh state! Type "N" for entering setup

Part 2: Configure basic switch settings

1. On the switch, set the following:

hostname to "SwitchX" where X is your (student 1's) Foster Workstation #)
VLAN 1 IP address to 192.168.100.X where X is your (student 1's) Foster Workstation #
Set the "enable" password  to one of your choosing (enable secret xxxxxxxx)
Only one student should know the password!
Set the console password:
line console 0
password xxxxxxxx
login
Only one student should know the password!
Set the switch to encrypt passwords in the config
service password-encryption
2. Save the settings to the startup configuration

copy running-config startup-config (or copy run start)
3. Type "exit" until you are logged out of the switch - it should now prompt you for a login (console password)

4. Screenshot: Showing Student 1's switch asking for login

Part 3: Configure Student 2's switch

Repeat Parts 1 and 2 on the other switch (this will be for student 2)
Screenshot: Showing Student 2's switch asking for login
Part 4: Password Recovery

1. Console into Student 1's switch again.  The student who does not know the password to that switch will need to get access to it - without losing the configuration!

2. Power off switch - and power on again holding Mode button for ~15 seconds

3. From recovery mode:

Mount (initialize flash)
Renanme (do not delete) config.text
e.g. "rename flash:config.text flash:config.old"
Type "boot" to load switch
4. Switch will now boot to default config (type no  (N) for setup)

5. You are now able to access the switch (enable mode etc...) but the config is not loaded.

6.Next you will type rename flash:config.old flash:config.text to rename the configuration file with its original name.

Switch#rename flash:config.old flash:config.text
Destination filename [config.text]

!--- Press Return or Enter.

Switch#

7. Then, you can copy the former configuration file into running memory.

Switch#copy flash:config.text system:running-config
Destination filename [running-config]?

!--- Press Return or Enter.


8. The configuration file is now reloaded. You can overwrite the current passwords that you do not know.  For example:

Sw1# conf t


!--- To overwrite existing secret password

Sw1(config)#enable secret <new_secret_password>

!--- To overwrite existing console password

Sw1(config-line)#line con 0
Sw1(config-line)#password <new_console_password>

 

9. Save new changes with "copy run start"

10. Reboot the switch with "reload" command

11. Switch will now allow you to login with new passwords!

Part 5: Reset Passwords on other switch
1. Repeat Part 4 on 2nd switch!

Part 6:

Create 2 entries in your Tech Journal.  These will provide the instructions to perform these actions in future labs

"Resetting Catalyst 3750 to Factory Default"
"Resetting Password on Catalyst 3750"
Submission:

