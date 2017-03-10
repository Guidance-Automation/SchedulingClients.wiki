When hosting services using either the [[default ports]] or custom settings, windows firewall will usually block the ports. Before following these steps, make sure that the [[Port sharing service]] is enabled.

These instructions assume you are hosting the services on either Windows 7 or Windows 10.

## Inbound rules

1. Open *Windows Firewall with Advanced Security* by typing *Windows Firewall* into the search box and selecting the appropriate option. 
2. Begin by clicking *Inbound Rules* in the tree view in the left window. The main window will pane will now display active firewall inbound rules.
3. Right click on *Inbound Rules* in the tree view and select the *New Rule...* option on the context menu.
4. The *New Inbound Rule Wizard* window is now displayed. Select *Port* as the type of rule you would like to create, then click *Next*.
5. Select *TCP* for port type and select specific local ports. Enter *11002-11003, 41916-41918* in the text box, and click *next*.
6. Ensure that the *Domain, Private* and *Public* checkboxes are checked in the *Profile* section.
7. Select *Allow the Connection* in the action to specify and click *Next*.
8. Give the rule a suitable name, e.g. *Scheduling Services TCP Connection* and then click *Finish*.
9. **Repeat steps 3-8, but in step 5, select *UDP* instead and in step 8, use the name *Scheduling Services UDP Connection*.**

## Outbound rules

1. Open *Windows Firewall with Advanced Security* by typing *Windows Firewall* into the search
box and selecting the appropriate option. 
2. Begin by clicking on *Outbound Rules* in the tree view in the left window.
3. Right click on *Outbound Rules* in the tree view and select the *New Rule…* option on the
context menu.
4. The *New Outbound Rule Wizard* window is now displayed. Select *Port* as the type of rule
you would like to create, then click *Next*.
5. Select TCP for port type and select specific local ports. Enter 11002-11003, 41916-41918 in
the text box, and click Next.
6. Select *Allow The Connection* as the action to specify and click *Next*.
7. Ensure the *Domain, Private* and *Public* checkboxes are checked in the *Profile* section and
click *Next*.
8. Give the rule a suitable name, e.g. *Scheduling Services TCP Connection* and then click Finish.
9. **Repeat steps 3-8, but in step 5, select *UDP* instead and in step 8, use the name *Scheduling Services UDP Connection*.**
