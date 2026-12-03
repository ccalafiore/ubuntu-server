# Installation

1. Select the language of the OS

2. Select the Keyboard layout

3. Check the Type of installation. Check either "Ubuntu Server" or "Ubuntu Server (minimized)". Also, check "Search for third-party drivers".

## Network configuration

Follow the instructions below to configure your network and when you are done, select "Done" to continue.

### Connect to Wifi

This is optional if you have an Ethernet connection.

To connect to your Wifi, follow these steps:
1. Click on a Wifi interface with "TYPE" "wlan".
2. Click on "Edit Wifi".
3. Click on "Choose a visible network", find and select your Wifi name, enter your Wifi password, and click on "Save".

### Configure a static IP address

- Select an interface that you want to configure. This interface can have any "TYPE" value. Note that the "TYPE" value
"eth" is an Ethernet interface and "wlan" is a Wifi interface.

- Select "Edit IPv4".

- Select "Manual" in the field "IPv4 Method".

- In "Subnet", enter your IP range of your network. It would be "192.168.0.0/24" in most home networks.

- In "Address", enter your server static IP address like "192.168.0.200".

- In "Gateway", enter your router's IP address. You can run `ipconfig` and find it in the output field "Default
Gateway". In most case, it would be "192.168.0.1".

- In "Name servers", enter "8.8.8.8,8.8.4.4".

- You can leave "Search domains" blank.

- Select "Save".

For more info about how to configure a static IPv4 address, watch this [video](https://youtu.be/2Btkx9toufg?si=5bEYdWzPwK_JYH1_&t=342)


## Proxy Configuration

You can leave it blank for now and continue by selecting "Done".

## Ubuntu archive mirror configuration

Leave the default one and select done to continue.

## Guided Storage Configuration

On the page "Guided storage configuration", select "Custom storage layout", and then select "Done".

## Storage configuration

On the page "Storage configuration", follow the steps below. Please, proceed with caution.


### Install OS into a LVM into a RAID-1 array

1. Create Partition for the Bootloader.
   - Choose N drives you want to install the OS on. N must be any positive integer. 
   - Select each chosen drive, choose "Reformat", and confirm "Reformat".
   - Select the first reformated drive and choose "Use As Boot Device". Then, select each of the other N-1 drives and
choose "Add As Another Boot Device". This creates partition 1 in each of the N drives.

2. Create Partition for Boot.
   - For each of the N drives, select its "free space" and choose "Add GPT Partition". Write "2.004G" in the field "Size".
Select "Leave unformatted" in the field "Format". Click on "Create". This creates partition 2 in each of the N drives.
   - Select "Create software RAID (md)". In the new menu, leave the default name "md0" in the field "Name". Select "1
(mirrored)" in the field "RAID level". Select the new unformatted 2.004G partition 2s of the N drives and choose
"Create".
   - Select "free space" in the RAID-1 "md0" and choose "Add GPT Partition". Leave blank the field "Size" to use the
maximum available space (2.000G) of "md0". Select "ext4" in the field "Format". Select "/boot" in the field "Mount".
Click on "Create".

3. Create Logical Volume for Root.
   - For each of the N drives, select its "free space" and choose "Add GPT Partition". Leave blank the field "Size" to use
all remaining drive space. Select "Leave unformatted" in the field "Format". Click on "Create". This creates partition 3
in each of the N drives.
   - Select "Create software RAID (md)". In the new menu, leave the default name "md1" in the field "Name". Select "1
(mirrored)" in the field "RAID level". Select the new unformatted partitions 3s of the N drives and choose "Create".
   - Select "free space" in the RAID-1 "md1" and choose "Add GPT Partition". Leave blank the field "Size" to use the
maximum available space of "md1". Select "Leave unformatted" in the field "Format". Click on "Create". This creates
partition 1 of the RAID-1 "md1".
   - Select "Create volume group (LVM)". In the new menu, leave the default name "vg0" in the field "Name". Select the new
unformatted partition 1 of the RAID-1 "md1" and choose "Create".
   - Select the "free space" in the LVM "vg0" and choose "Create Logical Volume". In the new menu, leave the default name
"lv-0" in the field "Name". Leave the "Size" field blank to use all available space of the LVM "vg0". Select "ext4" in
the field "Format". Select "/" in the field "Mount".

The "FILE SYSTEM SUMMARY" table At the top of the page should now look like this:

| MOUNT POINT | SIZE   | TYPE      | DEVICE TYPE                      |
|-------------|--------|-----------|----------------------------------|
| /           | *      | new ext4  | new LVM logical volume           |
| /boot       | 2.000G | new ext4  | new partition of software RAID 1 |
| /boot/efi   | 1.049G | new fat32 | new partition of local disk      |



