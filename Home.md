<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">
<html>
<head>
	<meta http-equiv="content-type" content="text/html; charset=utf-8"/>
	<title></title>
	<meta name="generator" content="LibreOffice 5.2.7.2 (Linux)"/>
	<meta name="author" content="linux_user "/>
	<meta name="created" content="2017-11-11T21:29:34.530333635"/>
	<meta name="changedby" content="linux_user "/>
	<meta name="changed" content="2017-11-11T23:22:11.011735185"/>
	<style type="text/css">
		@page { margin: 0.79in }
		p { margin-bottom: 0.1in; line-height: 120% }
		a:link { so-language: zxx }
	</style>
</head>
<body lang="en-US" dir="ltr">
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt"><b>7
GPU mining rig using Debian Linux as OS</b></font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt"><b>Summary</b></font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">To
satisfy my interest in blockchain and mining technologies, I build a
7 GPU mining rig using a PRIME Z270-A motherboard and Debian Linux as
operating system. Since I met some quite interesting challenges to
get all 7 GPUs working fine, I decided to share my experience.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">I
hope this story is of use for others building their own mining rigs.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt"><b>Hardware</b></font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">After
some experiments converting old PCs, with 3 PCI Express slots, into
cheap mining rigs, I decided to build one from scratch using new
components only.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">The
shopping list for my mining rig is:</font></font></p>
<ol>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">One
	PRIME Z270-A motherboard with 7 PCI Express slots</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">One
	Intel Pentium G4400</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">One
	Artic Silver 5 heat transfer paste for good heat transfer from the
	cooling body to the processor</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">One
	Crucial standard 8 GB DIMM DDR4-2133 SDRAM</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">One
	Cooler Master MasterWatt Lite 700 Watt power supply</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">One
	Kingston A400 SSD 120 GB drive</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Seven
	GPUs type GeForce GTX 1050 Ti OC 4G</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Six
	riser sets for placing 6 of the 7 GPUs next to the motherboard.</font></font></p>
</ol>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">The
motherboard was chosen because of the large number of 7 PCI Express
slots. Small disadvantage is that the lay-out of the motherboard is
such that only one GPU can be placed on it. All other GPUs need to be
placed elsewhere using risers but since these are very cheap if
bought through, for example, AliExpress, this is quit acceptable.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">The
processor could also have been a cheaper Intel Celeron but the Intel
Pentium G4400 was chosen for to make the system sufficiently fast to
use it as a desktop computer during mining.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">The
power supply is rated 700 Watt, which is slightly overrated to
increase its lifetime. After overclocking the 7 GPUs, the total
system uses roughly 600 Watt and the power supply stays cool.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">The
8 GB SDRAM and 120 GB SSD drive were chosen to speed up the system so
that it can be used as Desktop computer during mining.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">The
GeForce GTX 1050 Ti OC 4G GPUs are definitely not the fastest ones
for mining. On ethereum they mine about 10.5 MH/s (windows) to about
11.5 MH/s (Linux). After overclocking they appear to mine a very
stable 13.4 MH/s. Since these GPUs are relatively cheap and have
relatively low power consumption figures, they appeared to produce
the highest mining profit per invested euro in The Netherlands,
November 2017 as compared to other commercially available GPUs.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt"><b>Building
the rig</b></font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">There
are plenty of youtube videos on how to connect power supply,
processor, SDRAM, SSD Drive and riser sets to a motherboard so I'll
skip this step.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Figure
1 shows a photo of the rig that was just built on a wooden plank.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><img src="rigmateo_html_b6432d900cf52dc5.jpg" name="Image1" align="left" width="651" height="366" border="0"/>
<font face="Arial, sans-serif"><font size="2" style="font-size: 11pt"><i>Figure
1. Photo of the mining rig</i></font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt"><b>Configuration
of the motherboard</b></font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Correct
configuration of the BIOS appears to be crucial for making the system
to work well with 7 GPUs. It was observed that, out of the box, the
motherboard only supported 3 GPUs at the same time and connecting
more GPUs resulted in a system that hangs before starting up the
operating system. This issue occurs both in Windows and Linux.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">A
very good tutorial for configuring the PRIME Z270-A motherboard can
be found on youtube https://www.youtube.com/watch?v=DR-FkpU2KfI </font></font>
</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">A
short action list to configure the motherboard:</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<ol>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Remove
	all the USB 3.0 cables from the 7 PCI Express slots so that the GPUs
	are not connected to the motherboard.</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Start-up
	the motherboard by pressing the start button on the motherboard and
	go into the BIOS. If no operating system is installed yet, this
	happens automatically, otherwise press the del button during startup
	until you end up in the BIOS.</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Goto
	Advanced -&gt; Tools -&gt;Asus EZ Flash 3 utility and select via
	Internet (while the network cable is connected to the motherboard)
	-&gt; next -&gt; Flash update -&gt; follow instructions and update
	the firmware through DHCP connection. During the process the
	motherboard will reboot. The firmware update for this rig was:
	PRIME-Z270-A-ASUS_109.zip. If any future updates cause trouble,
	download this one from ASUS, save it on a USB stick and update the
	BIOS from USB stick.</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">After
	updating, enter the BIOS again, press F7 to enter the advanced mode
	-&gt; advanced -&gt; system agent SA conf. -&gt; DMI/OPI conf. -&gt;
	DMI max link speed must be set to gen2</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Go
	back one level and select PEG Port conf.  -&gt; PCIEX16-1 link speed
	-&gt; choose gen2, then PCIEX16-2 link speed -&gt; chose gen2, then
	PCIe spread spectrum clocking -&gt; choose disabled.</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Go
	back 2 levels and select PCH configuration -&gt; PCI Express conf.
	-&gt; PCIe speed -&gt; choose gen2.</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Go
	back 2 levels and choose On board device configuration -&gt; HD
	audio controller -&gt; choose disabled.</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Go
	back to advanced settings, choose APM configuration -&gt; restore
	power loss -&gt; choose power on</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Go
	back to advanced settings -&gt; boot section -&gt;fast boot &gt;
	choose enabled, Next boot -&gt; choose fast boot, Post delay time -&gt;
	choose 0 sec, Above 4G decoding -&gt; choose enabled.</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Now
	save these settings and reboot and your motherboard is prepared for
	dealing with 7 GPUs.</font></font></p>
</ol>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">These
motherboard settings make sure that all GPUs are recognized, and that
the rig restarts automatically after power loss.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt"><b>Installing
the Debian Linux OS and software</b></font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">It
is noted that in November 2017, Debian Stretch is the most recent
distribution. However, it appeared that under Debian Stretch, issues
occur with the NvidiaGraphicsDrivers. The drivers install correctly
following the procedure on
<a href="https://wiki.debian.org/NvidiaGraphicsDrivers">https://wiki.debian.org/NvidiaGraphicsDrivers</a>
but issues were encountered during configuration and overclocking of
the GPUs. In order not to loose time, Debian Jessie 8.9 was installed
and under this OS the drivers worked like a charm.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">How
to install Debian Linux from a USB stick is described in detail
elsewhere. Here, I just mention a few headlines:</font></font></p>
<ol>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Download
	the netinstall debian-8.9.0-amd64-netinst.iso from a repo.</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Copy
	it on a freshly formatted USB stick e.g., using dd if=
	debian-8.9.0-amd64-netinst.iso of=/dev/sdb bs=1M conv=noerror</font></font></p>
	<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Note:
	in this case sdb is the device id of the usb stick</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Put
	the USB stick in the motherboard, restart the system and enter the
	BIOS</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Choose
	the USB stick as primary boot device (it may be the case that this
	step is not required) and save and exit the BIOS.</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Choose
	Graphical installation and follow instructions.</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Once
	the software is to be selected, choose MATE as favorite desktop and
	uncheck the others, also check the last option which is something
	like &quot;install basic functionality&quot;</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Start-up
	the system and login as superuser by typing su and root password</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Now
	add your username to the sudoers group: sudo usermod -aG sudo user</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Make
	sure no password is asked for when using sudo: type su visudo and
	edit the file. Look to the line: %sudo ALL=(ALL:ALL) ALL and change
	it into  ALL=(ALL:ALL) NOPASSWD:ALL</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Realize
	autologin for the MATE GUI: edit the file /etc/lightdm/lightdm.conf
	and in this file search for the lines:</font></font></p>
	<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">#autologin-user=</font></font></p>
	<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">#autologin-user-timeout=0</font></font></p>
	<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Remove
	the # from these lines and type your username after the = of the
	first line.</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Connect
	1 GPU to the slot closest to the rim of the motherboard and connect
	the monitor to this GPU. This is to make sure that a GPU is present
	during driver installation. It should also work without doing this
	but I observed with some motherboards that this is required to make
	sure that the GPUs are recognized after driver installation.</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Install
	the drivers for Debian Jessie following the instructions on
	</font></font><a href="https://wiki.debian.org/NvidiaGraphicsDrivers"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">https://wiki.debian.org/NvidiaGraphicsDrivers</font></font></a><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">
	Just for your own reference: Nvidia drivers Version 375.66 (via
	jess</font></font><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">i</font></font><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">e-backports)</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Install
	nividia-cuda-toolkit by: sudo apt-get install nvidia-cuda-toolkit</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">It
	appears that after installing, one package is missing:
	libcurl4-openssl-dev. Install this manually by typing: sudo apt-get
	install libcurl4-openssl-dev</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">If
	you now connect 1 to 5 GPUs (always during power OFF), they will be
	recognized. You can check this by typing nvidia-settings.</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">If
	you connect more than 5 GPUs the system will hang before start-up.
	This has something to do with the max number of screens that is
	supported. So we will have to introduce virtual screens. For this
	purpose (and later for overclocking), nvidia-xconfig must be
	installed. You can do this by downloading the corresponding .deb
	file or from the repository. To do the latter, edit the file
	/etc/apt/sources.list and add the following line: deb
	http://ftp.de.debian.org/debian jessie main contrib</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">After
	the previous step type sudo apt-get update and then sudo apt-get
	install nvidia-xconfig </font></font>
	</p>
	<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Now
	the nvidia-xconfig will be installed.</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Now
	power off the computer, install 5 GPUs and login. </font></font>
	</p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Type:
	nvidia-xconfig-a --cool-bits=28 --allow-empty-initial-configuration </font></font>
	</p>
	<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">This
	will automatically generate a new xorg.conf file in /etc/X11 and
	define a virtual screen per extra GPU</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Restart
	the computer, login and shut it down again. Now connect GPU 6 and
	GPU 7, restart the computer and you will see that now all GPUs are
	recognized. Now again type:</font></font></p>
	<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">nvidia-xconfig-a
	--cool-bits=28 --allow-empty-initial-configuration and a new
	xorg.conf configuration file will be made for all 7 GPUs.</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Now
	check with nvidia-settings that all GPUs are recognized and if yes
	then congratulations, you successfully installed 7 GPUs on one
	motherboard.</font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Because
	of the virtual screens, the menu buttons on the task bars and the
	time may appear 7 times. You can click on one of them, then attach
	them to the task bar, then click on the attached one again and
	select remove from task bar. After this all 7 buttons disappear.
	After this you can add the button again and this time only 1 button
	will appear, as it should.</font></font></p>
</ol>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt"><b>Installing
mining software</b></font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">I
used the claymore dual miner for </font></font><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">dual
</font></font><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">mining
</font></font><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">of
ethereum and siacoin </font></font><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">in</font></font><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">
nanopool, see <a href="https://eth.nanopool.org/">https://eth.nanopool.org</a></font></font><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">
</font></font><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">for
more info and downloading the required software.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Just
for the sake of reproducibility: I used the following version of
mining software that you can download at nanopool:
Claymore.s.Dual.Ethereum.Decred_Siacoin_Lbry_Pascal.AMD.NVIDIA.GPU.Miner.v9.6.-.LINUX.tar.gz</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Obviously
you can also install your favorite mining software.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt"><b>Autostarting
the miner after power failure</b></font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">This
appears to be less straightforward as it seems when you use the
claymore mining software (and probably also other software). What you
would like to happen after a power failure is that the computer
automatically restarts, logs in and starts the miner.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">The
automatic restart was realized during configuration of the
motherboard. The autologin during installation of the Debian Jessie
software, so we only need to make sure that the miner automatically
starts.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">What
we would like it to do is open a terminal, start the miner and send
the output generated during the mining process to the terminal in
order to monitor what is going on. However, to realize this, we
should start the miner after logging into the GUI and not before
that.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">An
obvious way to start the miner after each reboot would be to define a
cronjob. However, this is executed before logging into the GUI. There
are some tricks to go around this, but several issues were
encountered.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">A
very simple procedure to deal with this is to go to System -&gt;
Control Center -&gt; Startup Application and to activate a bash
script there that starts the mining process. This appears to work
using xterm by adding a start-up program using the menu and by typing
following command line in the program:</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">xterm
-hold -e sudo bash /home/user/Desktop/claymore/miningscript.bash</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">-hold
makes sure that the terminal does not close. miningscript.bash is the
mining script and it is assumed that this script is present in a
claymore directory placed on the Desktop of user with name &quot;user&quot;.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt"><b>Overclocking
of the miner</b></font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">During
software installation, we have prepared the miner for overclocking.
The overclocking procedure is also not straightforward since
overclocking using the nvidia-settings functionality does not work
because the software was intentionally developed to &quot;forget all
settings&quot; when the computer is restarted.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">In
order to deal with this a bash script was made that overclocks the
GPUs each time the computer is restarted:</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">nvidia-settings
-a [gpu:0]/GPUGraphicsClockOffset[2]=175</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">nvidia-settings
-a [gpu:0]/GPUMemoryTransferRateOffset[2]=1300</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">nvidia-settings
-a [gpu:1]/GPUGraphicsClockOffset[2]=175</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">nvidia-settings
-a [gpu:1]/GPUMemoryTransferRateOffset[2]=1300</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">nvidia-settings
-a [gpu:2]/GPUGraphicsClockOffset[2]=175</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">nvidia-settings
-a [gpu:2]/GPUMemoryTransferRateOffset[2]=1300</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">nvidia-settings
-a [gpu:3]/GPUGraphicsClockOffset[2]=175</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">nvidia-settings
-a [gpu:3]/GPUMemoryTransferRateOffset[2]=1300</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">nvidia-settings
-a [gpu:4]/GPUGraphicsClockOffset[2]=175</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">nvidia-settings
-a [gpu:4]/GPUMemoryTransferRateOffset[2]=1300</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">nvidia-settings
-a [gpu:5]/GPUGraphicsClockOffset[2]=175</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">nvidia-settings
-a [gpu:5]/GPUMemoryTransferRateOffset[2]=1300</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">nvidia-settings
-a [gpu:6]/GPUGraphicsClockOffset[2]=175</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">nvidia-settings
-a [gpu:6]/GPUMemoryTransferRateOffset[2]=1300</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">This
script overclocks the 7 GPUs thereby increasing the hasrate on
ethereum from roughly 11.5 MH/s to 13.4 MH/s. The total hashrate of
the system was most of the time 94 MH/s.</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">Now
suppose the above script is in a file called overklokkuh.bash</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">You
can make sure that this script is executed each time on start-up by
adding a start-up program in  System -&gt; Control Center -&gt;
Startup Application and typing following command line in the program:</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">xterm
-e sudo bash overklokkuh.bash</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt">In
the above case, it is assumed that the file overklokkuh.bash is
present in the user's home directory ~/</font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt"><b>Cheers
and have fun!!!</b></font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font face="Arial, sans-serif"><font size="2" style="font-size: 11pt"><b>Mateo
Mayer</b></font></font></p>
</body>
</html>