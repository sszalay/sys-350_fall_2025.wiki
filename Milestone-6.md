## Lab Steps & Deliverables:

1.
Use Rufus to install Windows Server 2019 onto a USB stick.

<img width="355" height="486" alt="{4D94D83A-7D1D-4160-A378-0114542C18CB}" src="https://github.com/user-attachments/assets/0a35f107-7803-43c0-8db1-9b7853604eb7" />

2.
Use iKVM to access the `super25` server after plugging in the USB stick.

<img width="740" height="269" alt="{3A8C95AB-95F4-45C9-A6E1-F9DF289398EA}" src="https://github.com/user-attachments/assets/8fe96f86-6bd7-4fe0-9eb8-998c808cbba8" />

3.
Rest `super25` so we can boot with the USB.

<img width="215" height="183" alt="{547AB82F-3FE9-472C-B21D-5532DCCC8B00}" src="https://github.com/user-attachments/assets/b92a8664-9608-4f0e-9470-58bb79ae4cd9" />

4.
When you reset the server open the virtual keyboard and on the `second` supermicro splash screen spam `F11` for the boot menu to popup.

*This is the 1st splash screen*
<img width="840" height="592" alt="{58731E64-5600-467E-B7AF-85040433193D}" src="https://github.com/user-attachments/assets/a7c862db-a6b4-41e4-9209-cbdbf9eaa3c4" />

5.
Then selexct the `UEFI` of your USB in the boot menu.

<img width="347" height="347" alt="{DA90E015-0D19-43EE-B817-084A9C6D0C7C}" src="https://github.com/user-attachments/assets/c669c0f6-19da-4d7a-b1e4-0f093de81ccb" />

6.
If you get an error screen you need to go back and re invoke the boot menu and select `UEFI` USB not the one thats just the USB. Otherwise, this should have worked and you will be at this screen.

<img width="651" height="486" alt="{C34128BC-F258-4E74-AFA3-6BB1715A32EE}" src="https://github.com/user-attachments/assets/dd1225d2-4f1b-4662-ad53-5e2072d59b85" />

7.
Hit `Next` then click `Install now`.

<img width="648" height="474" alt="{B4772927-6E9C-4E14-B7E9-1B1785543A67}" src="https://github.com/user-attachments/assets/8ce6d3da-b428-49a1-b9b8-ecc928f6b17b" />

8.
Next select the last one on the list in this case `Windows Server 2019 Datacenter Evaluation (Desktop Experience)` then hit `Next`.

<img width="683" height="501" alt="{0B6D3DED-857B-4814-930B-88A91B117A42}" src="https://github.com/user-attachments/assets/927f7b7b-b5f6-430d-a621-67935ba614bf" />

9.
Accept the license terms then hit `Next`.

<img width="668" height="500" alt="{82F2D4F8-AFD6-4853-975C-2479E2294329}" src="https://github.com/user-attachments/assets/d4241c9e-2f7e-44f9-b05d-91b3e16c336e" />

10.
Hit `Custom Install`.

<img width="666" height="499" alt="{46FC9D29-129F-4B51-A651-CDF49340AD97}" src="https://github.com/user-attachments/assets/9f1ccff3-0e9c-4e9c-8ed3-0513b3aa5b4f" />

11.
Now on this screen we will have a bunch of partitions from when we have ESXi running on this. Just delete all of them until we just have a ton of unallocated space.

*Before deleting partitions*

<img width="659" height="494" alt="{AA6EC5B2-3F59-4350-94C9-01DC8EDCA1D9}" src="https://github.com/user-attachments/assets/e546386d-8f8a-4d05-9dad-b76d1e6a0771" />


*After deleting all of the partitions*

<img width="676" height="501" alt="{287E1421-6AA9-488C-A793-9C4372110FA3}" src="https://github.com/user-attachments/assets/3671098f-ed11-45b0-b650-f301aef80c5f" />

12.
Select the drive and hit `Next`.

<img width="669" height="514" alt="{71549B42-C832-490F-8BE0-CF06E0D88CE0}" src="https://github.com/user-attachments/assets/e26dc0fe-3b35-4a80-8040-e33979374b80" />

13.
Now the installation will actually begin. This took about `10 mins` then it restarts after.

<img width="674" height="496" alt="{410D5FBF-4FCD-435C-857B-497C122B3AC8}" src="https://github.com/user-attachments/assets/1b392d6b-1d8d-49ce-a2ac-fa61f9925bbe" />

14.
After the automatic reboot you will be at this screen. Create a password for `Administartor` and save it!!. Then Login.

<img width="1026" height="764" alt="{2D3295BD-7E74-4623-BA6C-D58B080DFB89}" src="https://github.com/user-attachments/assets/c9e76c4f-d4e5-477b-92be-ab3e8693a12a" />

15.
After logging in your screen will look like this. Select `Yes` to be discoverable on `cyber.local`.

<img width="1047" height="796" alt="{91E3FEAB-E252-45F5-8A73-BBFE477CD89A}" src="https://github.com/user-attachments/assets/966e3afd-d51a-498a-abe0-b4ad4daf68a9" />

16.
Next open up `PowerShell` then run the command `sconfig`. Select the option to configure the network adapter settings. Then set the network adapter address. Set it to this. After a popup will ask if you want other PC's to discover this one. Select `Yes`.

```
IP: 192.168.3.225
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.3.250
```

<img width="372" height="85" alt="{5BB54F70-3DC8-438A-9215-E5F93CD05FBC}" src="https://github.com/user-attachments/assets/00518b51-e969-47a3-983b-59c7729b5142" />

17.
Then go back and do the same thing with the DNS servers.

```
DNS 1: 192.168.4.4
DNS 2: 192.168.4.5
```

<img width="460" height="56" alt="{7A18199C-263B-4834-9A63-49BBA2A56E1D}" src="https://github.com/user-attachments/assets/23a40020-d4f0-42b9-ab37-439f43a3c242" />

18.
Next to Install or `Hyper-V` we run this `PowerShell` command. Heres the link to the [page](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/install-hyper-v?tabs=powershell&pivots=windows-server) I found this command. After enter `Y` then the server will restart. Make sure if you are looking at that link your on the `Windows Server` side not regular `Windows`. If you do run that command all it does is enable it so just run the correct line of `PowerShell` and you'll be good.

```
Install-WindowsFeature -Name Hyper-V -ComputerName <computer_name> -IncludeManagementTools -Restart
```

<img width="680" height="40" alt="{0E1F7976-3819-45D2-B383-0465D979258A}" src="https://github.com/user-attachments/assets/732b0a3c-ca21-453d-a15f-5955ccbad1c9" />


19.
While its rebooting unplug your USB if you haven't already. When you log back in you should see Hyper-V in the Server Manager and have Internet connection.

<img width="918" height="667" alt="{0480C616-0692-4EF8-8BD5-91743A56A6FC}" src="https://github.com/user-attachments/assets/202248b0-e3ff-4950-a598-615a9ceebd34" />

20.
Go to `Control Panel > Network Connections > Change Adapter Settings`. Go and `disable network device` to all of them besides `Ethernet 8`.

*before*

<img width="799" height="601" alt="{08C1A866-BDB8-4A6B-8E44-9ADD967E53C7}" src="https://github.com/user-attachments/assets/04b6554b-380e-4cf4-a6c0-c292876f1134" />

*after*

<img width="805" height="608" alt="{83F063B4-BCD3-4AF8-9377-EA1B9977EF67}" src="https://github.com/user-attachments/assets/1e76ccae-0cc2-41eb-92eb-45f56e4678d1" />

21.
Back in `PowerShell` run `sconfig` and chnage the hostname to `super25`. This prompt another reboot.

<img width="344" height="20" alt="{A50C8D68-EDBA-4848-9274-DD823798DB27}" src="https://github.com/user-attachments/assets/194708d0-8d3e-462f-9b74-e81b6767c517" />

22.
Search for `Hyper-V Manager` in the search bar. Also pin it to the taskbar for ease of use. Then select `SUPER25` and open the virtual switch manager.

<img width="972" height="731" alt="{2BD1673F-A318-4132-AE39-3855E28F01CA}" src="https://github.com/user-attachments/assets/ba1ae732-b04f-4d1f-a9bc-f48514174e1c" />

23.
Create a new `external` virtual switch called `Hyper-V WAN`. Make sure it is connected to our network adapter *(since we disable all but the one we need there should only be one but you can go back to control panel to double check)*. Make another one but this one is an `internal` switch called `LAN-INTERNAL`.

<img width="307" height="57" alt="{7F5330D6-9101-4AC2-8C3B-45B102B6ED1A}" src="https://github.com/user-attachments/assets/473e7dec-8866-4199-857d-1b2b6e5f8530" />

<img width="235" height="152" alt="{0E04581B-580B-438C-BACF-DD3D6E1D04CF}" src="https://github.com/user-attachments/assets/810c7645-1701-419f-adeb-b71d88e82830" />

24.
Back in the `sconfig` menu change the `Date & Time` to be `Eastern Time`. Also set updates to `Manual`.

<img width="461" height="495" alt="{AF0C96F3-8264-4E36-A37C-355B71A438B1}" src="https://github.com/user-attachments/assets/2c0f8eb4-8902-4f13-8864-1b4b76926ee7" />

### Deliverable 1:

25.

<img width="1033" height="788" alt="{F5A0AB9D-9DA8-4FED-926A-4880CBDB630E}" src="https://github.com/user-attachments/assets/8ca4895b-6811-445e-bdda-0c1e70b022e6" />

26.
In Server Manager click `Local Server` and on the right side it says `IE Enhanced Security Configuration` click that and set it to off. After that go and install `Google Chrome` on `Internet Explorer`.

<img width="718" height="465" alt="{03250CB4-BBD1-43F4-B39E-ED3301A910DA}" src="https://github.com/user-attachments/assets/36fc80ff-93de-47e6-8283-9a8ae3b543e9" />


27.
With `Google Chrome` type in this URL `https://aka.ms/WACDownload`. After it downloads open it. Click `Next` then accept the terms, then click 'Next' after it installs it will prompt your to select a certificate. Choose `Generate a self-signed cert`.

<img width="699" height="571" alt="{78299AA6-F853-460B-ABF6-2E5FB52F8958}" src="https://github.com/user-attachments/assets/7238e633-8f38-4fc9-b81d-580841fe53b0" />

28.
After `Windows Admin Center` is installed it will open in the browser, and update all of the extensions for like 5 mins.

<img width="1025" height="770" alt="{1489F915-789A-4733-B2D6-7CD4880C6B69}" src="https://github.com/user-attachments/assets/e53927c7-7cbb-4944-afc2-5a275f17abce" />

### Deliverable 2:

29.

<img width="1051" height="790" alt="{E45CFED3-C653-4EC6-9EA4-BF22A4208D6D}" src="https://github.com/user-attachments/assets/42666280-a293-4786-81bc-5831855ea5e3" />

30.
Next go back to Hyper-V Manager to create a new VM. But before that this is a good time to setup `Chrome Remote Desktop`.

<img width="940" height="722" alt="{4030A274-743F-48CC-AA00-68DA84EBBF90}" src="https://github.com/user-attachments/assets/d46a7699-9735-48dc-9610-3283c76d64ae" />

31.
To get the ISOs needed to install an OS on your VMs goto `rackstation2.cyber.local` and sign in with your `cyber.local` creds.

<img width="1060" height="623" alt="{4C30563C-312D-4D90-9C32-92CECE283C01}" src="https://github.com/user-attachments/assets/7a529650-7fd6-4f9f-9a61-b15e33b04697" />

32.
Here are the settings for my `fw-super25` which is my pfSense VM.

<img width="306" height="723" alt="{8561EA67-959E-4D3D-8948-8BDE40736998}" src="https://github.com/user-attachments/assets/1895d348-f3bd-48b0-9e28-dbaa79f68d38" />

33.
Do the same thing make a VM with a 21.7gb win11 hard drive on rackstation. Here are the settings. (By the way if you hit finish when making this VM and it freezes just wait it will be made.)

<img width="302" height="760" alt="{9F9AB4E9-9319-43F0-B817-C2C5CC5EB702}" src="https://github.com/user-attachments/assets/e707174f-810e-43b3-99d3-3136f32e7127" />

34.

`Here I had issues I couldn't figure out:`
* my VMs couldn't ping google

