IF SERVER:

     DHCP = STATIC

## Setting Up Machine

make sure AD server is connected to the machines it needs to talk to

Super secret admin password for AD01: HzNq5Oh95wqW

Password for samuel.greitzer-ADM: V05dBZiA*Uz6hYv9V05d

run server manager (found in start menu)

Configure network settings and rename computer, make sure time zone and server is set correctly

## Install ADDS

go to the Manage dropdown in server manager and select add new roles and features.

leave setup wizard on default settings EXCEPT for on server roles (big list of services) select Active Directory Domain Services and include management tools.

Select option to restart server after installation

ADDS is now installed

## Turning ADDS On

click the little flag next to manage (should have a yellow exclamation mark)

promote this server to a domain server

create a new forest (save the trees!)

provide a DSRM password for use if the server becomes borked

DSRM password for ad01: Mss!c0987

will ask for TLD server but for this lab we don't need one

Let the wizard autofill all options after this point and install

After restart you can now login as a domain admin

## Creating a DNS Record

Open Server manager and select All Servers on the left menu (this will cause it to scan for a dns server, i think, and a DNS option will appear on the menu as well as a couple other options)

select DNS right click on the server and select DNS manager from options

Under Forward Lookup Zones folder, right click the desired domain and select new host(A or AAAA)

input hostname and IP, check create associated pointer (PTR) record

Right click Reverse Lookup Zones and New Zone

Input network ID and create

Go back to your Forward Lookup entry and edit properties, Uncheck-recheck update PTR and apply

## Creating Domain Users

From Server Manager select AD DS

Right click the server you want to add to, select "active directory users and computers"

Right click "Users", "New > User"

Fill in information

Add roles by right clicking the user and "Add to a group"

Change workstation DNS to server IP address

Change workstation domain to created one (Control panel > System and Security > System > Change settings)



