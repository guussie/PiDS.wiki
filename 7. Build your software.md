It is advised that you familiarise yourself first with the Raspberry Pi and how to set it up. There are many guides available on the web.

This guide assumes that you have a basic understanding of how to set up your Raspberry Pi and how to operate your Raspberry Pi through an ssh connection with a computer.

In this guide I use an Apple Mac to set up the Raspberry Pi. You can find many instructions how to do the same using a Windows based computer.

Flash the SD Card

download wheezy-raspbian from here:

http://www.raspberrypi.org/downloads

Plug the SD Card into your computer
Open Disk Utility
Erase full disk
Open Terminal
Check disk name	df -h
Disk name = /dev/disk1s1 (assumed name, check for the actual name and number)
In Disk Utility, Unmount the SD Card, leave SD Drive in the SD card reader slot
Go to Terminal

Type the following command:

	sudo dd bs=1m if=~/Downloads/2014-12-24-wheezy-raspbian.img of=/dev/rdisk1

Change the name of the downloaded image file and the disk name as appropriate.

Wait for the SD card to be written. This can take several minutes.

Type the following command:

	sudo diskutil eject /dev/rdisk1

Remove the SD Card


First start of the Raspberry Pi

Put the SD card in your Raspberry Pi, connect the Raspberry Pi to your network using an ethernet cable, connect the XMOS USB to I2S card to the Raspberry Pi using an appropriate USB cable, connect the DAC to the USB to I2S card and power up both the Raspberry Pi as well as the DAC.

Connect to your Raspberry Pi through ssh. Open a Terminal window and type the following command:

	ssh pi@192.168.1.64

when asked for the password, type:

	raspberry

Configure RPi

Type the following command:

	sudo raspi-config

using the menu, set locale to en_GB.UTF-8
set correct time zone
expand the root partition to fill the drive
update raspi-config
set memory share to 16 (no display will be used)
change host name to Classik (or other)

Save the changes by rebooting the Raspberry Pi.

Once rebooted, log in to the Raspberry Pi again using ssh as described above.


Preparing the Raspberry Pi for software installation

Before we are going to install the necessary software, we need to prepare the Raspberry Pi.

Type the following command:

	sudo apt-get update

wait for the update to finish. Now type:

	sudo apt-get upgrade

wait for the upgrade to finish

Remove the Python games:

	sudo rm -rf python_games

Remove some other stuff we don’t need:

	sudo rm -rf /opt/vc/src/hello_pi/hello_video/

Clean up:

	sudo apt-get autoremove
	sudo apt-get clean

Disable swap:

	sudo swapoff -a
	cd /var
	sudo dd if=/dev/zero of=swap bs=1M count=100

During the software installation we will need to copy some files to the Raspberry Pi. The easiest way to do this is by using a service called Samba. To install Samba, type:

	cd
	sudo apt-get install samba samba-common-bin

wait for samba to install

edit the samba configuration file:

	sudo nano /etc/samba/smb.conf

in the Athentication section make sure:

	security = user 

un-comment all printing
	[homes]
	read only = no	(this way you can copy files to the RPI)
	browsable = yes

add new section [root]
	[root]
    		comment = Root
    		path = /
    		writable = yes
    		force user = root
    		force group = root

ctrl-x and Save.

allow user pi to be a Samba user. Type:

	sudo smbpasswd -a pi

enter password “raspberry” twice.

restart the Samba service. Type:

	sudo service samba restart

test the settings. Type:

	sudo testparm -s

We need to tell the Raspberry Pi to use the USB audio. Type:

	sudo nano /etc/modprobe.d/alsa-base.conf

Change:

	options snd-usb-audio index=-2

to:

	# options snd-usb-audio index=-2

and add the following line at the end:

options snd-usb-audio nrpacks=1

ctrl-x, y, enter

Next step is to set the Pi’s cpu to work always at its full power. This is due to the fact that mpd for an unknown reason doesn’t trigger the scaling governor to increase computing speed while in use. By enabling the “performance” option, we’ll be sure that mpd has the full power it deserves.

First, we check out which power management profile we have:

	cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
	powersave

Ok, let’s put the Pi in performance mode:

	sudo su
	echo -n performance > /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
	exit

Check again with previous command to see if it is effective.

	cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor


Install the ohMediaPlayer

The below instructions have been taken from PeteManchester’s github web site.

https://github.com/PeteManchester/MediaPlayer

First we install necessary player software:

	sudo apt-get install mplayer mpd mpc

We ned to configure mpd:

	sudo nano /etc/mpd.conf
change the line:

	format “44100:16:2″ # optional

to:

	#format “44100:16:2″ # optional

Uncomment group and change group name:

	group “audio”

Change binding:

	bind_to_address "any"

Uncomment auto_update:

	#auto_update "yes"

Change alsa settings:

audio_output {
type "alsa"
name "My ALSA Device"
device "hw:0,0" # optional
# format "44100:16:2" # optional
# mixer_device "default" # optional
# mixer_control "PCM" # optional
# mixer_index "0" # optional

Uncomment the buffer settings:

audio_buffer_size "2048"
buffer_before_play "10%"

ctrl + x and enter to save.

Now, we will restart mpd. Type:

	sudo /etc/init.d/mpd restart


Now we will install the actual mediaplayer.

On your computer, go to the following web site:

https://github.com/PeteManchester/MediaPlayer

On the bottom right, click on Download ZIP.

Once downloaded, unzip the downloaded package (this will be done automatically on a Mac).

Use the iNet Network Toolbox (Mac App Store) to find the IP address of your Classik Raspberry Pi.

In Finder (or in the Explorer on a Windows computer), connect to the Classik computer. If you don’t see Classik in your shared devices, click on Go in the menu and select Connect to server. Type:

smb://192.168.x.y

Substitute the IP address with the IP address you found using iNet.

Copy the mediaplayer folder to the /root/home/pi folder, this should include the mediaplayer_lib folder.

In Terminal, type:

	cd med*

Now type:

	sudo chmod +x run.sh
	sudo vi run.sh

Remove ^M characters in run.sh and the files in the scripts folder with vi as follows (type the exact sequence!). Windows user may not need to do this:

	:%s/^M//g

(to enter ^M, type Ctrl-V, then Ctrl-M)

Save the file by typing:

	:wq


Edit the scripts in the mediaplayer/scripts folder. Type:
	cd scripts
In the mediaplayer.sh script put the correct path to your mediaplayer directory (normally you don’t need to change anything here).
In the mediaplayer.init script edit the USER and GROUP (normally you don’t need to change anything here).
Remove the ^M characters from the files (Windows users may not need to do this). Type:
	sudo vi mediaplayer.sh
	:%s/^M//g
	:wq

and type:

	sudo vi mediaplayer.init
	:%s/^M//g
	:wq

	
Now type the following commands:
	sudo install -m 755 -T mediaplayer.init /etc/init.d/mediaplayer
	
	sudo install -m 755 -T mediaplayer.sh /usr/local/bin/mediaplayer

	sudo insserv mediaplayer

Once the service is installed mediaplayer will be started when the raspberry pi boots up. You can also run the following commands:
	sudo service mediaplayer status/start/stop/restart
If for any reason you need to remove the mediaplayer service, use the following command
	insserv -r mediaplayer
Now edit the properties. Type:

	cd ..

	sudo nano app.properties

Change the mediaplayer_friendly_name from Default to Classik.

Change mediaplayer_enable_avTransport from true to false.

Change web server port to 80:

web_server_port=80

Ctrl-x, y, enter.


Create the InputSources.xml file so that it look exactly like below:

	sudo nano InputSources.xml

Copy the text below into the file:

<?xml version="1.0" encoding="UTF-8"?>
<Sources default_pin="7" standby_pin=”5”>
        <Source>
                <name>PlayList</name>
                <type>Playlist</type>
                <GPIO_PIN>13</GPIO_PIN>
        </Source>

        <Source>
                <name>Radio</name>
                <type>Radio</type>
                <GPIO_PIN>13</GPIO_PIN>
        </Source>

        <Source>>
            <name>Receiver</name>
            <type>Receiver</type>
            <GPIO_PIN>13</GPIO_PIN>
        </Source>

        <Source>
            <name>AirPlay</name>
            <type>NetAux</type>
            <visible>false</visible>
            <GPIO_PIN>13</GPIO_PIN>
        </Source>

        <Source>
            <name>Spotify</name>
            <type>Analog</type>
            <visible>true</visible>
            <GPIO_PIN>13</GPIO_PIN>
		<START_SCRIPT>sudo service squeezelite start</START_SCRIPT>
		<STOP_SCRIPT>sudo service squeezelite stop</STOP_SCRIPT>
        </Source>


</Sources>
Ctrl-x, y, enter.

Plugins
The install files also contain two plugins in the ‘plugins’ directory.
AlarmClock – Simple alarm clock to start playing the radio or playlist at a certain time, the volume and playlist shuffle can also be set and also a time can be set to put the mediaplayer into standby
LCDDisplay – at the moment only registers for updates to meta data and meta text and writes the information to the log file. Eventually the aim is to use Pi4J to drive an LCD to display the information..
If you don’t want to use either of the plugins just delete the folders..

NOTE
On the latest version of wheezy the Audio did not work, I found this fix
#Fix ALSA Sound problem 
http://www.raspberrypi.org/phpBB3/viewtopic.php?f=66&t=7107
Ok, found system wide solution. I'm don't know yet why it's working, though. Just configure alsa-lib with standard:
CODE: SELECT ALL
pcm.!default {
        type hw
        card 0
}

ctl.!default {
        type hw
        card 0
}


LCD Plugin

	cd mediaplayer/plugins/LCDDisplay

	sudo nano LCD.xml

change the content of this file to this:

<?xml version="1.0" encoding="UTF-8"?>
<LCD columns="16">

    <lcdrow><text>[ARTIST] - [ALBUM] -[TITLE] - [DATE{yyyy}]</text></lcdrow>
    <lcdrow><text>[TIME]</text></lcdrow>
    <lcdrow><text>Line 3</text></lcdrow>
    <lcdrow><text>Line 1</text></lcdrow>
    <lcdstandby><text>[SYS_DATE{dd.MM.yyyy hh:mm}]</text></lcdstandby>
    <lcdstandby><text>[SYS_MEMORY_USED] [SYS_CPU_TEMP]C</text></lcdstandby>
</LCD>
