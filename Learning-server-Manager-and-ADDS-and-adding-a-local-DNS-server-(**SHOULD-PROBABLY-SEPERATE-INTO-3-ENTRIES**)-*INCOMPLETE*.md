IF SERVER:
    DHCP = STATIC
## setting up Machine

make sure AD server is connected to the machines it needs to talk to

Super secret admin password for AD01: HzNq5Oh95wqW

run server manager (found in start menu)

Configure network settings and rename computer, make sure time zone and server is set correctly

## Install ADDS

go to the Manage dropdown in server manager and select add new roles and features.

leave setup wizard on default settings EXCEPT for on server roles (big list of services) select Active Directory Domain Services and include management tools.

Select option to restart server after installation

ADDS is now installed

##turning ADDS on

click the little flag next to manage (should have a yellow exclamation mark)

promote this server to a domain server

create a new forest (save the trees!)

provide a DSRM password for use if the server becomes borked

DSRM password for ad01: Mss!c0987

will ask for TLD server but for this lab we don't need one

Let the wizard autofill all options after this point and install

After restart you can now login as a domain admin

## Creating a DNS record

Open Server manager and select All Servers on the left menu (this will cause it to scan for a dns server, i think, and a DNS option will appear on the menu as well as a couple other options)

select DNS right click on the server and select DNS manager from options

Password for samuel.greitzer-ADM: V05dBZiA*Uz6hYv9V05d

