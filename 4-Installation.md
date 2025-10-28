Take a fresh µSD card into a host computer card reader.

Download makesd: https://projects.goldelico.com/p/gta04-makesd/

Run (may need to run as root user to have access to the SD reader):

$ DEV=/dev/sdb /usr/local/bin/makesd -v latest retrode3

Please replace the /dev/sdb by the Linux device name of your µSD card reader.

Temporarily: install kernel, device tree and modules from

https://download.goldelico.com/letux-kernel/???

Then plug the µSD into the Retrode3 and power it on.

Ideally, you should then run an OS Upgrade from the Settings menu but
that is not strictly necessary for the first steps.