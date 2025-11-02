## Network Diagram:
`**this is before the completion of Milestone 2`

<img width="624" height="505" alt="487913910-f141e8a9-0fe6-4e78-a8e7-562908f56db5" src="https://github.com/user-attachments/assets/046414b7-2d5a-4e86-95e2-a7d006491fcf" />

## Lab Steps & Deliverables:

1.
Log onto the VMware ESXi Host Client, and go to your datastore browser. Open the ISO's folder and click upload. Choose Windows Server 2019. Then wait for it to be uploaded.

<img width="931" height="511" alt="{241F7921-ABF9-46DD-9CB8-FC56E5BD67C4}" src="https://github.com/user-attachments/assets/876eec89-fdaa-4de9-9ce4-83ec9e535cb8" />

2.
Next we are going to make a new VM for our ADDS server.

<img width="1050" height="668" alt="{ED6F41B9-745F-4A15-8920-190174C1D1F7}" src="https://github.com/user-attachments/assets/6ae734e1-2710-4ff1-9c9b-05cff761d82c" />

<img width="654" height="424" alt="{8E929333-6335-451B-B688-9FEDED5FCD3C}" src="https://github.com/user-attachments/assets/7f3ae405-d11e-4fdf-ac26-878c8261694e" />

<img width="726" height="558" alt="{3B03D51C-CBA4-4913-B2BB-354635F11BE7}" src="https://github.com/user-attachments/assets/91264cfd-cc53-40ba-b09f-e039d8b237d8" />

3.
Then power on the VM and open it. Click through the Windows Server 2019 installer. A window will popup with 4 types of installation. Make sure you choose the second one `DESKTOP ENVIRONMENT`. When you get here wait for install.

<img width="1030" height="803" alt="{D272DE0E-B936-4950-A5BE-68D7B3F414C5}" src="https://github.com/user-attachments/assets/659080c4-5381-4bf7-addc-a4fe8b21e5e0" />

4.
After a while the installation with end up to a big screen telling you to create an admin user name and password. Here you want to enter `Ctrl+Shift+F3`. This will bypass. After waiting a little bit more. You should be put into a windows environment with a sys-prep window in the middle. If you can't use the mouse. Use the `TAB` key to navigate to `Windows -> Windows PowerShell -> PowerShell`. Inside the PowerShell window run the command `sconfig`.

<img width="1031" height="800" alt="{A74C69CB-EB39-47EE-A37B-202487B187D7}" src="https://github.com/user-attachments/assets/0132a637-698c-4ec7-892c-b7b2156deda2" />

<img width="911" height="789" alt="{0ED8DE08-211F-4872-9382-1B9B7170F06F}" src="https://github.com/user-attachments/assets/16803d81-43ad-4353-bb8c-85edf8b6741f" />

5.
Next hit `6` to make sure you have all of the updates. Then Hit `6` to set updates to manual. Next hit `9` for date and time. Then in the new window change the time zone to eastern standard time. You might also have to change the time to be correct after that.

<img width="949" height="781" alt="{205C266A-36F7-453C-840C-F491C749AA2C}" src="https://github.com/user-attachments/assets/13fb4561-37c5-45b3-93da-9a3491557dc2" />

<img width="585" height="606" alt="{88549453-3B83-49DB-B5B6-F924CCAE3C97}" src="https://github.com/user-attachments/assets/9ee7c397-66be-4913-9915-37744cfaa5dd" />

6.
Next in the top right of the VM window select `Actions > Guest OS > Install VMware Tools`. A small window will pop-up in the corner. Select it and then run the setup64. Install as normal. After it installs a window will pop-up and say to restart, do as follows.

<img width="716" height="783" alt="{79ACDC1C-7FE9-4421-B7AB-744B19E5AF34}" src="https://github.com/user-attachments/assets/31dc5fd4-afd4-4d96-91ae-c42de09ac1e7" />

<img width="408" height="191" alt="{C8170152-11D3-44C3-8AB1-E01BC9083F7C}" src="https://github.com/user-attachments/assets/88f13d8a-4fb9-4678-b566-1bad6e46e1e5" />

7.
Once you have booted back into the VM. Open a PowerShell Window and run through this code LINE BY LINE. BEFORE MAKE SURE YOU ARE ON `VM Network`. Also keep in mind you need a complex password for thr new `deployer` user, so make sure to write it down somewhere.

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
# a good time to complete via remote ssh
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
Write-Host "Create a deployer user: Enter Password"
$pw = Read-Host -AsSecureString
New-LocalUser -Name deployer -Password $pw -AccountNeverExpires -PasswordNeverExpires:$true
Add-LocalGroupMember -Group Administrators -Member deployer
Write-Host "Pull down unattend.xml and then sysprep the box"
wget https://raw.githubusercontent.com/gmcyber/480share/master/unattend.xml -Outfile C:\Unattend.xml
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml
Write-Host "Set Power to High Performance"
powercfg -setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c
```

8.
After it will restart the VM finish the sysprep. Then when you get to the login screen poweroff the VM. Then switch the network back to `350-internal` and switch the CDROM to `Host Device`. Then take a snapshot and call it `Base`

<img width="454" height="606" alt="{5EE9DCC8-FAF2-4C8B-BE57-131E7D52977A}" src="https://github.com/user-attachments/assets/976b022b-c182-4b40-9279-bb2dbc77496e" />

9.
After powering on the VM again make sure to set a password for the `Administrator` user. Next when you boot into the desktop open PowerShell and run `sconfig` and apply these settings:

```
IP: 10.0.17.4/24
GW: 10.0.17.2
DNS: 10.0.17.2
Hostname: dc1-scott
Domain Name: scott.local
```

<img width="453" height="113" alt="{9E2F19AD-5DE3-4BB7-8197-2045D42C67CB}" src="https://github.com/user-attachments/assets/491a38ea-2e48-4609-b3ef-a4a59b3a3889" />

10.
Open Server Manager, and click `Manage` in the top right corner. Then select these server roles to add:

<img width="787" height="559" alt="{0FDEEF80-7BDD-44E8-9745-149E9118FA83}" src="https://github.com/user-attachments/assets/bd696304-3320-4ad0-b045-e7549fae7633" />

11.
After the installation has finished click on `promote this server to a domain controller`. In the new pop-up window select `Add a new forest` and give it a name. 

<img width="892" height="568" alt="{F7239557-44B6-4CB7-B7D6-4701B96564AF}" src="https://github.com/user-attachments/assets/b95667ff-3cc5-4ecd-9ffb-58e2d9c298e8" />

12.
Here are the settings for setting up the domain. Also make sure you didn't set the workgroup to your domain name. If you did go back to sconfig and change it.

<img width="764" height="623" alt="Screenshot 2025-10-01 at 2 41 14 PM" src="https://github.com/user-attachments/assets/5ffba01f-48e1-4ba6-8a6c-917b5141c5d4" />

<img width="764" height="622" alt="Screenshot 2025-10-01 at 2 41 26 PM" src="https://github.com/user-attachments/assets/a34b5cc7-6ade-41dd-ad31-d3c5b38bc38c" />

<img width="770" height="628" alt="Screenshot 2025-10-01 at 2 41 33 PM" src="https://github.com/user-attachments/assets/abfa85dc-3290-43c5-9677-1885de0cf386" />

<img width="771" height="623" alt="Screenshot 2025-10-01 at 2 41 39 PM" src="https://github.com/user-attachments/assets/4ae3f8c1-067a-4a54-923c-d244d860f12b" />

<img width="771" height="623" alt="Screenshot 2025-10-01 at 2 41 52 PM" src="https://github.com/user-attachments/assets/c6f046fd-9bc8-49ad-8364-2efafe622742" />

<img width="769" height="626" alt="Screenshot 2025-10-01 at 2 42 31 PM" src="https://github.com/user-attachments/assets/e678f500-d0b3-4834-8194-a0fca79260a9" />

After the installation the machine will restart.

13.
After the restart and logging back in. We will next make a named admin user following this naming convention `yourname-adm`. After creating this user we will add them to `Domain Admins` and `Enterprise Admins`

<img width="1099" height="747" alt="Screenshot 2025-10-01 at 3 14 43 PM" src="https://github.com/user-attachments/assets/a3a34d35-2e07-498b-8760-12c3ad1c31fb" />

<img width="443" height="380" alt="Screenshot 2025-10-01 at 3 15 25 PM" src="https://github.com/user-attachments/assets/411aa09e-b0e0-439a-9880-675e3265998f" />

<img width="897" height="458" alt="Screenshot 2025-10-01 at 4 10 36 PM" src="https://github.com/user-attachments/assets/93ebba48-d3e4-4cf3-80ce-db2c39d0b90e" />

<img width="467" height="264" alt="Screenshot 2025-10-01 at 4 11 13 PM" src="https://github.com/user-attachments/assets/8d69f7fc-3325-4f97-9849-7b37360d1e61" />

14.
Next we will set up A and PTR records for `pf-25` and `mgmt-01`. Also make sure that `dc01` gets a PTR record:

<img width="1098" height="660" alt="Screenshot 2025-10-01 at 4 16 28 PM" src="https://github.com/user-attachments/assets/b1a0c774-2912-498d-883e-5847c6eae5bb" />

<img width="766" height="539" alt="Screenshot 2025-10-01 at 4 19 23 PM" src="https://github.com/user-attachments/assets/12d23a1b-7bd5-4a43-9919-e691eb074706" />

DONT FORGET `dc1` PTR

<img width="412" height="469" alt="Screenshot 2025-10-01 at 4 25 09 PM" src="https://github.com/user-attachments/assets/198bbf62-9750-4d77-a705-552aa90a7f5c" />

Test with a ping to the hostname instead of the IP:

<img width="479" height="375" alt="Screenshot 2025-10-01 at 4 24 15 PM" src="https://github.com/user-attachments/assets/934572ad-59de-4735-9aa5-1ebe860ca501" />

15.
Next do the same for the IPMI and vCenter (which is not installed yet)

<img width="352" height="366" alt="Screenshot 2025-10-01 at 4 34 02 PM" src="https://github.com/user-attachments/assets/9fd26e39-7c77-4bed-aede-aadb3778fbb0" />

<img width="508" height="395" alt="Screenshot 2025-10-01 at 4 35 16 PM" src="https://github.com/user-attachments/assets/ebf70cff-cbea-4bf1-b9a5-c25174beedc0" />

<img width="353" height="366" alt="Screenshot 2025-10-01 at 4 36 26 PM" src="https://github.com/user-attachments/assets/09b2da3e-02fe-44e5-8856-4eaa0de8816e" />

16.
Next go back to `mgmt-01` run `nmtui` and change the DNS to be 'dc1-scott'. Also change the search domain to `scott.local`:

<img width="1104" height="692" alt="Screenshot 2025-10-01 at 5 09 28 PM" src="https://github.com/user-attachments/assets/1247f450-77b1-42f6-a1d7-3c6bb0bd6663" />

### Deliverable 1:

17.
For the first deliverable run this command on `mgmt-01`:

```
ssh scott-adm@scott.local@10.0.17.4
```

<img width="1107" height="700" alt="Screenshot 2025-10-01 at 5 01 32 PM" src="https://github.com/user-attachments/assets/3613770d-3e97-43d1-9638-da46061e246d" />

big commands used in this deliverable:
```
Get-ADUser scott-adm | Get-ADPrincipalGroupMembership | Select-Object name

Get-DnsServerResourceRecord -ZoneName scott.local -RRType A
```

18.
This next major part of this milestone is installing/setting up vCenter. Here is the link to the video tutorial provided in the documentation: https://drive.google.com/file/d/1IjURvaxPwUdoBzInhBUXNPHzI1FZfX9q/view. Before installing make sure everything is in order beforehand.


On `mgmt01` make sure your connected to the domain and to `Wired connection 2`
<img width="342" height="290" alt="Screenshot 2025-10-04 at 2 58 57 PM" src="https://github.com/user-attachments/assets/eca0da68-1c89-4e9b-a603-b61aaa871c5e" />

Then run these few commands to test connectivity (obviously this ping won't be successful this is to show that we have made records for vcenter):
<img width="981" height="775" alt="Screenshot 2025-10-04 at 3 13 07 PM" src="https://github.com/user-attachments/assets/03f32476-87a7-4931-85d9-943ae454e27f" />

We can also add `super25.cyber.local` to `/etc/hosts`:
<img width="742" height="731" alt="Screenshot 2025-10-04 at 3 17 16 PM" src="https://github.com/user-attachments/assets/ab8ea7ce-5482-4fac-a65a-d4de747aee72" />

<img width="753" height="298" alt="Screenshot 2025-10-04 at 3 19 51 PM" src="https://github.com/user-attachments/assets/bd6fedc4-3cce-4485-a18a-77b3677e16ac" />

19.
Now we need to connect to `pool.ntp.org`. For me this didn't work I would try to start `ntpd` and it would stop immediately. So i decided to continue with installing vCenter.

<img width="1405" height="418" alt="Screenshot 2025-10-07 at 3 24 06 PM" src="https://github.com/user-attachments/assets/2c477f86-2396-4906-93a4-d54d845ba096" />

20.
Now to install vCenter we first need to mount the cd to the `mgmt01` box. Make sure to hit the connect switch before saving the settings. After it should be on the `mgmt01` desktop.

<img width="808" height="616" alt="Screenshot 2025-10-08 at 10 42 37 AM" src="https://github.com/user-attachments/assets/422ce0fa-f9c7-40a7-8901-5c78207a16d1" />

<img width="277" height="507" alt="Screenshot 2025-10-08 at 10 42 47 AM" src="https://github.com/user-attachments/assets/efd87613-d8b9-4b02-9293-1ccee7c5ca2d" />

21.
Double click on the disc then enter you password. After I ran these commands to start the UI installer.

```
cd /media/champuser
cd VMware\ VCSA/
cd vcsa-ui-installer/
cd lin64/
./installer
```

Which gets this window to pop up:
<img width="1038" height="833" alt="Screenshot 2025-10-08 at 10 54 57 AM" src="https://github.com/user-attachments/assets/f23991de-508e-4270-94d7-3fb1592459b4" />

22.
Here are the creds for the install page:

```
192.168.3.225

443

root

(ESXI HOST CLIENT PASSWD)
```

23.
Then set a VCSA root password and DON'T FORGET IT!! Then next set small and THIN DISK!!

<img width="786" height="539" alt="{503EF3F1-16C3-41EB-8905-98A18B11E405}" src="https://github.com/user-attachments/assets/122e5119-e86a-48fc-ac4c-8d511e24003f" />

<img width="738" height="482" alt="{52A96667-E15D-440B-928C-7933C009C4AB}" src="https://github.com/user-attachments/assets/35313e5d-b457-497f-9452-ecc1d3055d0c" />

24.
Here are the config settings I set:

<img width="684" height="703" alt="{A2A6B274-58D1-4E24-A067-64A70AB1FCB3}" src="https://github.com/user-attachments/assets/f05bb430-f698-4f8c-b353-9024e464a79a" />

25.
After the Stage 1 install if you run into this:

Make sure that the vcenter server is connected to `350-internal`
<img width="935" height="347" alt="{D4025639-D5A4-4C86-B7D0-3DC5D9740E05}" src="https://github.com/user-attachments/assets/8fac9f52-a869-41af-a2a4-191effe533ad" />

26.
Next is this page:

<img width="1062" height="565" alt="{3958D479-53F7-4D15-967C-6362AA72B6E3}" src="https://github.com/user-attachments/assets/fdb81b7f-8623-42bc-b3e7-a2cdf29f65cf" />

27.
Create SSO SAVE password!!

<img width="750" height="595" alt="{CD7C4964-C4DD-43E4-9DFF-39195A0854C3}" src="https://github.com/user-attachments/assets/f7f8e872-b8c2-404b-b858-80f049c936eb" />

28.
Success!!

<img width="960" height="325" alt="{D2D15DA5-F8D6-465D-AFA5-2AB035D5B438}" src="https://github.com/user-attachments/assets/0f8f0892-2b09-4b1f-ba7b-b58d0c5f90fa" />

29.
goto `https://vcenter.scott.local:5480` and login with `root` and the passwd

`actually you can skip the update part`

30.
Next goto `https://vcenter.scott.local:443` and login with `administrator@vsphere.local` and the passwd. Then once your in create a new datacenter called `SYS350`.

<img width="508" height="513" alt="{B3E33FB3-C890-4AED-A509-61891F0478E0}" src="https://github.com/user-attachments/assets/9ce29f34-5be7-4209-9c19-130d3ee082c0" />

31.
Next we need to add a host to the new datacenter.

<img width="510" height="399" alt="{B996630D-4C74-4365-BDBC-CDCFDAE11832}" src="https://github.com/user-attachments/assets/e953296c-695f-4871-a0e0-e17a092e9702" />

32.
Here are the settings to add the host:

<img width="867" height="176" alt="{6341B49F-EAAD-4D2C-AB73-62A3FABCC399}" src="https://github.com/user-attachments/assets/a2deae49-bf3d-4205-b4f1-1fb4c59df016" />

<img width="877" height="215" alt="{F94A079E-F4BB-4CE0-BCF6-7FC3432BAEDA}" src="https://github.com/user-attachments/assets/0b2d8bf7-2f32-43a9-aaae-f743b4297b99" />

<img width="966" height="371" alt="{3895D71B-E1A3-40F7-AB7C-EAE5C122F165}" src="https://github.com/user-attachments/assets/cb9713ac-ee4f-4723-b4c8-81bde260e7ec" />

<img width="932" height="478" alt="{9744634A-A5AC-4684-862C-90E6B1BD134B}" src="https://github.com/user-attachments/assets/f4f121f8-c08c-472c-afe4-41b734fa5839" />

<img width="918" height="367" alt="{2AB15790-4023-44D8-AD49-1E330B71EC70}" src="https://github.com/user-attachments/assets/42a38374-2132-4943-8be3-82079b96485b" />

<img width="738" height="357" alt="{51FF9606-04BA-4D8F-B6A0-D929495187F1}" src="https://github.com/user-attachments/assets/75ca0d1a-f555-4917-b8e4-9a5cf693a99f" />

<img width="760" height="377" alt="{588068D3-DC71-4729-B916-9FD283B1428D}" src="https://github.com/user-attachments/assets/2cf7e2d8-ffd0-4c7b-accf-d94998114a40" />

### Deliverable 2:

33.

<img width="1373" height="626" alt="{6C634D84-0DD9-4278-945D-A84C99C1AD07}" src="https://github.com/user-attachments/assets/407136d9-f78a-4ff0-9f52-a8f534cb5876" />

<img width="911" height="553" alt="Screenshot 2025-10-29 at 12 53 45 PM" src="https://github.com/user-attachments/assets/0c029036-ded0-48c8-9373-b61c54202a90" />

34.
Next to join vcenter to the domain click the hamburger menu in the top left. Then under Single Sign On click Configuration.

<img width="1023" height="709" alt="Screenshot 2025-10-30 at 1 00 18 PM" src="https://github.com/user-attachments/assets/49753228-a48a-4928-a77d-fb21fbd2420f" />

<img width="604" height="391" alt="Screenshot 2025-10-30 at 1 01 04 PM" src="https://github.com/user-attachments/assets/cbe3fa31-25b4-4f83-b3c9-fa66f3e732a5" />

<img width="841" height="349" alt="Screenshot 2025-10-30 at 1 01 21 PM" src="https://github.com/user-attachments/assets/0dc6d1ef-b46c-49c2-8f05-5b2f7bf440ad" />

35.
Error here stopped me from continuing.