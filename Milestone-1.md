## Network Diagram:

<img width="624" height="505" alt="{1FE290C3-B9E5-4D21-A3EE-358CEEBD749E}" src="https://github.com/user-attachments/assets/f141e8a9-0fe6-4e78-a8e7-562908f56db5" />

## Lab Steps & Deliverables:

1.
I took my USB and used rufus to install the ESXI installer on the USB.

<img width="481" height="666" alt="{B2BE48C9-2E41-4FAC-9DF1-7352F2133350}" src="https://github.com/user-attachments/assets/80c04fe1-7d00-4bdb-93f7-8d49be274704" />

2.
I access my server via it's IP address: 192.168.3.175, and then opened up the iKVM window.

<img width="1079" height="302" alt="{BDA8AECA-A47D-4CFC-8F13-9B9B98F90185}" src="https://github.com/user-attachments/assets/86ada360-cdd6-4bb5-abde-71dedca0cdf7" />

3.
I selected power control, and chose reset from the drop down.

<img width="910" height="92" alt="{3CBF7CEC-04D7-4804-9EEE-024AC0853830}" src="https://github.com/user-attachments/assets/43c2dffa-17f7-4091-85e4-e473158d4491" />

4. 
Open up the virtual keyboard, and wait for the second splash screen to open the boot manger with F11.

5.
Selected to boot from my USB.

6.
Click through the next menus, and select to install to the server.

7.
Created and wrote down the ESXi root password.

8.
When the installation is finished make sure to REMOVE the USB before you reboot the system.

9.
After the reboot login with the Root ESXi credentials.

10.
Next select the option 'Configure Management Network'

11.
In here change the IP (192.168.3.225/24), Gateway (192.168.3.0), and DNS (192.168.4.4)(192.168.4.5) settings.

12.
Confirm all of the changes and then restart the system.

### Deliverable 1:

13.
Then open a new google tab and search the host IP (192.168.3.225).

<img width="902" height="367" alt="{38B9D197-6C31-4206-92E0-1D6014357E9D}" src="https://github.com/user-attachments/assets/108b0a11-4b7c-400c-81b4-5278f4014b8e" />

### Deliverable 2:

14.
Next go to storage on the left side and rename you datastore to (datastoreX-superX)

<img width="1239" height="353" alt="{3D6E4313-B2E0-40DE-9437-055AD7F126FB}" src="https://github.com/user-attachments/assets/664a2d83-592f-4af1-b128-0c593371b68d" />

### Deliverable 3:

15.
Next go under the Networking tab, and create a new Vswitch called '350-internal' and remove the uplink.

<img width="539" height="220" alt="{663DD740-75AF-4AD0-87AE-F2667649391C}" src="https://github.com/user-attachments/assets/ff332dc4-d408-4f28-b8b4-6c47bc0dd727" />

16.
Then make a new portgroup named the same as the Vswitch you just made, and make sure to link it to that Vswitch.

<img width="689" height="349" alt="{EBA43EA4-2E1E-4014-847F-44026AC49103}" src="https://github.com/user-attachments/assets/e9b96708-1587-441a-ae62-9d71789df079" />

17.
Go to VM's and select the option to create a new VM.

18.
In here I first started to create my PfSense VM. MAKE SURE IT IS THIN PROVISION!!

<img width="591" height="329" alt="{BAD2D6C7-5BF9-4EBE-98E9-9083DC6A211C}" src="https://github.com/user-attachments/assets/8f14e946-5487-4b37-8eb0-98092d242038" />

19.
Then go to the datastore browser, create a new folder called ISOs and upload the ISO from the X share drive.

<img width="954" height="335" alt="{B513577E-BF48-4F8F-9DA1-6E5493183C31}" src="https://github.com/user-attachments/assets/5fdfe12f-6bf5-461d-b22a-d21a63bab7b2" />

20.
Go through the installation. Make sure to press space to select the drive. When it prompts to reboot. `Power off > Switch CD to Host Device > Power On`

21.
The configure the interfaces as:

`WAN --> vmx0`

`LAN --> vmx1`

22.
When it finishes booting power off, and create a snapshot called `Base`

23.
Next we will assign IP's to both of the interfaces with option `2`:

`vmx0 --> 192.168.3.35/24`
`default gateway --> 192.168.3.250`

`vmx1 --> 10.0.17.2/24`
`no dhcp`

24.
Next make the VM for mgmt-01. Its the same process as before but with different specs. Don't forget THIN PROVISION!!!

<img width="592" height="343" alt="{DFB0A033-9622-4B83-8C7F-818616A2EFCA}" src="https://github.com/user-attachments/assets/aa8799dd-0cd1-472f-b5c0-c620f84f12ca" />

25.
Go through the install, and make a user and password.

26.
Once installed `Power off > Snapshot "Base > Power On"`

27.
Once back onto mgmt-01 login. Then open a terminal window and run `nmtui` edit the connect of `Wired Connection 2`
input the IP, Gateway, etc.

<img width="539" height="167" alt="{30A47D98-BF68-4A51-A423-6D44A4E41284}" src="https://github.com/user-attachments/assets/b261a0f3-b586-4173-a272-1b462468398c" />

28.
Then setup CRD on mgmt-01

29.
After on mgmt-01 open the web browser, and goto `10.0.17.2` Default creds are:

`admin`

`pfsense`

<img width="706" height="565" alt="{99AFC861-B575-4737-A1A4-C01CED7BFCB3}" src="https://github.com/user-attachments/assets/8e942dc2-d0c0-475d-b2e9-4cb69dbdede7" />

30.
Click through to change these settings:

<img width="772" height="443" alt="{2944F4C8-DD51-4F99-AE4D-A1A2C98E7719}" src="https://github.com/user-attachments/assets/888f67ce-4483-4ecc-84d9-217a950f4cf2" />

Make sure this is unchecked

<img width="619" height="164" alt="{8AE57AAB-AA80-4220-9E68-711F3349A7CD}" src="https://github.com/user-attachments/assets/e2d52698-6b26-4223-9356-f13b31a0e26b" />

31.
Then set and save a new admin password.

### Deliverable 4:

32.
Check to make sure everything is working with:

`ip a | grep 'inet'`

`ping -c 2 google.com`

<img width="848" height="466" alt="{8486B394-128E-4F59-B3BF-1E5AA345CE6B}" src="https://github.com/user-attachments/assets/690cd3f2-357d-4df2-b6a9-ad9cbe8eacaa" />
