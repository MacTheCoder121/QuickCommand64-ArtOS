ArtOS is a open-source free kernel that can be used freely*.
Here are some meanings for each file that is on the kernel.

keyboard.h:
keyboard.h are the keyboard drivers powered by transcribing key presses into bits of data,which are then
transformed into real English.

kernel.c:
kernel.c is the interface,it first reads VGA drivers (kernel.h) and then runs QC64

boot.s:
boot.s verifies the kernel like setting checksums and different variables used
in the system

grub.cfg:
Mostly used for linux distrbutions.grub is the first bootup screen,giving you dual boot options.
On this os,It can only boot ArtOS.

linker.Id:
manages storage space.

kernel.h:
kernel.h is the file that powers the vga drivers.Identifying colors and setting addresses.

Other files:

other files such as utils.c,type.c,and char.c are both for kernel.c or keyboard drivers.
although they are optional,they are used for such and should not be tampered with.

readme.md:
Why do you need this? your reading it!

(*PLEASE GIVE CREDIT STATING THAT THE KERNEL IS FROM ARTOS.I MADE THIS WITH
MYSELF.AT LEAST GIVE CREDIT.)