# AZERTY

When Apple launched the IIgs in France it obviously came with a French (AZERTY) keyboard. However, while that keyboard worked fine with legacy Apple II applications it was a disaster for modern GS/OS applications. The main problems were related to incorrect key mappings for several usual characters and no support for accented characters.

In order to be able to enter accented characters, users had to memorize complex unintuitive keyboard combinations. Since I used my computer not just for programming but also to produce documents, I decided this had to be fixed. The AZERTY New Desk Accessory (NDA) is quite simple, it hijacks the keyboard interrupt handler and examines what the user is typing. If an accent is typed, the key down event is ignored until the next character (presumably a vowel) is entered, at which time both characters are combined. If both characters cannot be combined, the NDA simply handles the key presses as independent events.

## Installation

Unpack the SHK archive on your startup disk. Copy the AZERTY file to the Desk.Accs folder inside your System folder.

[[https://github.com/huibert7/AZERTY/blob/master/Documentation/Screenshots/Info.jpg|alt=Information]]

Select the AZERTY NDA icon by clicking on it. Then, select the "Icon Info..." menu item under the Finder's "Special" menu and ensure that the Inactive check box is not checked.

You should now be able to see the AZERTY NDA under the Apple menu. When selecting it, you should see the following About box:

[[https://github.com/huibert7/AZERTY/blob/master/Documentation/Screenshots/About.jpg|alt=About]]
