## Creating a DNS Record

Open Server manager and select All Servers on the left menu (this will cause it to scan for a dns server, i think, and a DNS option will appear on the menu as well as a couple other options)

select DNS right click on the server and select DNS manager from options

Under Forward Lookup Zones folder, right click the desired domain and select new host(A or AAAA)

input hostname and IP, check create associated pointer (PTR) record

Right click Reverse Lookup Zones and New Zone

Input network ID and create

Go back to your Forward Lookup entry and edit properties, Uncheck-recheck update PTR and apply