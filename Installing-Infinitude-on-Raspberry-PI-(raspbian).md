# Here is quick guide to installing Infinitude on a Pi. 

It will cover what is needed to get a Pi image installed with the needed Perl modules and is designed for the relative beginner.  If you have questions please [ask me on the Cocoontech forum](http://cocoontech.com/forums/user/31818-scyto/) and will attempt to clarify and edit as needed.  Note I am a relative linux newbie so i make no warranties and no pretense that this is the best or only way to do this! - scyto

## Install Pi image

1. copy fresh raspian image on to SD card, insert in pi and boot
2. connect with SSH (or logon locally) and run raspi-config to expand file system
3. perform apt-get update and then apt-get upgrade
4. reboot
5. sudo apt-get install expat  - need to do or Wundeground install fails
6. sudo apt-get install libexpat1-dev   - need to do or Wundeground install fails

perl and cpan is installed by default on raspbian imaages.

## Prepare Perl
logon or use SSH  to get console and run these commands, yes they will take long time to complete and in general will install any dependencies needed - if you see errors they can generally be ignored because of this.  The sudo bash raises your level to root to ensure successful compilation

    sudo bash

    cpan Mojolicious
    cpan DateTime
    cpan IO::Termios
    cpan WWW:Wunderground::API 
    cpan Cache:FileCache
    cpan Data:ParseBinary
    cpan Digest:C
    cpan Cache
    cpan Config:Simple (this is only needed if using the cfg template file in the scyto branch, ignore for now)
    cpan 

this will take you into the cpan console for the next four commands
If cpan asks you questions about setup, just accept the defaults and then perform the commands

    r
    install  CPAN
    reload cpan
    exit

    exit  (note this exit is to leave the root bash and return you to the pi user context

##Install Infinitude

for ease i recommend you install infinitude into your home directory, by default on pi this will be /home/pi if you logged on as the default pi user.  To install infinitude run this command at the pi@raspberrypi ~ $ prompt.

    git clone https://github.com/nebulous/infinitude.git

ensure the infinitude file has execute permissions:

    cd /home/pi/infinitude (or just cd /infinitude)
    chmod +x infinitude 

Edit the infinitude file:

    sudo nano /home/pi/infinitude/infinitude

use the cursor keys to navigate, in the use lib section at the top of the file add the following
    
    use lib "usr/share/perl/5.14.2";

Note: if you're using a later version of perl, navigate to the usr/share/perl directory and use the correct version.

set you wunderground key and serial_tty if you are using it

to save press ctrl+x then press Y to save and press enter to accept the filename


Run infinitude to test
at the command line run (ensure you are in the infinitude directory):

    ./infinitude daemon

this will run infinitude on port 3000 so make sure you set the proxy setting on the thermostat to point to the ip address of your Pi and that  you set port to 3000

##Starting infinitude at Pi boot time

First you need to create a shell script Run this command to start your editor can be what ever you want, i suggest you put it wherever you put the infinitude file, for example /home/pi/infinitude

    sudo nano /home/pi/infinitude/start_infinitude.sh

to edit the file you use the cursor keys to navigate, type the following text, note is the same path you used above, don't forget the leading / - here i decided to use the port of 81 instead of the default of 3000

    #!/bin/sh
    cd /home/pi/infinitude
    
# this starts infinitude on port 81, change your infinitude.json file in the state directory if you wish to add a wunderground key
    ./infinitude daemon -l http://:81

to save press ctrl+x and they press Y to confirm the save and finally enter to accept the filename and save

next we need to set the file as executable, run the following command
     chmod +x /home/pi/infinitude/start_infinitude.sh

now we need to edit your rc.local to run this at startup
We will use your /etc/rc.local file to run infinitude at startup

Run this command to start your editor 

    sudo nano /etc/rc.local

to edit the file you use the cursor keys to navigate, type the following text anywhere in the file before 'exit 0' be careful not to break any other commands.

    #run infinitude to get data from carrier thermostat
    sudo /home/pi/infinitude/infinitude daemon -l http://81 > /dev/null 2>&1 &

 (I used port 81 but whatever port you choose - remember to set the proxy port on your thermostat to match)

the > /dev/null 2>&1 & is used to redirect output and prevent it from appearing on the system console if you are using a keyboard and mouse

use ctrl+x to save, press Y and then enter

next time you reboot your Pi should run infinitude automatically

### --to do--
add how to configure infinitude.json to add wunderground key and change tty if needed
step by step on how to use SSH, etc for true newbies