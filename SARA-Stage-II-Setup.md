# Group Policy
First, we need to create a Group Policy object for your domain.
1. From the start menu, open Control Panel.
2. Select Administrative Tools.
3. Select Group Policy Management.
4. From the menu tree, click Domains > [your domain’s name].
5. Right-click and select Create a GPO in this domain and Link it here.
6. Input Enable WinRM.
7. Click OK.

Next, edit the new Group Policy object you just created. When you are done, there will be three WinRM 
service settings enabled:
1. Allow remote server management through WinRM

    a. Right-click on the new Enable WinRM Group Policy Object and select Edit.

    b. From the menu tree, click Computer Configuration > Policies > Administrative 
Templates: Policy definitions > Windows Components > Windows Remote 
Management (WinRM) > WinRM Service.

    c. Right-click on Allow remote server management through WinRM and click Edit.

    d. Select Enabled to allow remote server management through WinRM.

    e. Enter an asterisk (*) into each field.

    f. Click OK.

2. Allow Basic authentication

    a. Right-click on Allow Basic authentication
    
    b. Select Enabled

    c. Click OK.
3. Allow remote server management through WinRM

    a. Right-click on Allow remote server management through WinRM 

    b. Select Enabled and enter asterisk (*) into each field

    c. Click OK

![image](https://user-images.githubusercontent.com/77768078/224428079-ceefdfe8-a320-4fc3-a444-bd280ad7ffde.png)

4. Enable Trusted Hosts
    

    a. Go back to the menu tree, click Computer Configuration > Policies > Administrative 
Templates: Policy definitions > Windows Components > Windows Remote 
Management (WinRM) > WinRM Client 


    b. Right-click on Trusted Hosts


    c. Select Enabled


    d. Enter the IP address into the field called Trusted Hosts List. To allow WinRM from the 
SARA virtual appliance only, by entering the appliance's IP address.


    e. Click OK.

![image](https://user-images.githubusercontent.com/77768078/224428328-4ae125bd-1842-4acc-90d5-6b77ca9563e2.png)

Now that Windows Remote Management has been enabled on the Group Policy, you need to enable the 
service that goes with it.
1. From the Group Policy Management Editor window, click Preferences > Control Panel Settings >
Services.
2. Right-click on Services and select New > Service.
3. Select Automatic as the startup.
4. Enter WinRM as the service name.
5. Select Start service as the service action.
6. All remaining details can stay on the defaults. Click O

# Firewall
Now you must allow for inbound remote administration by updating the firewall rules. 
When you’re done, there will be two rules enabled:
1. Windows Firewall: Allow inbound remote administration exception
    

    a. Using the Group Policy Management Editor, from the menu tree, click Computer 
Configuration > Policies > Administrative Templates: Policy definitions > Network > 
Network Connections > Windows Firewall > Domain Profile.


    b. Right-click on Windows Firewall: Allow inbound remote administration exception and 
click Edit.


    c. Select Enabled.


    d. Enter the IP address into the field called Allow unsolicited incoming messages from 
these IP addresses. To allow messages from any IP address, enter an asterisk (*) into 
each field. You can also restrict unsolicited incoming messages from the SARA virtual 
appliance only, by entering the appliance's IP address. Otherwise enter a commaseparated list that contains a combination of IP addresses (10.1.100.0), subnet 
descriptions (10.2.3.0/24), or strings (localsubnet) for the set of devices that will have 
access for remote administration.


    e. Click OK.

2. Windows Firewall: Allow ICMP exception

    a. Right-click on Windows Firewall: Allow ICMP exception and click Edit.


    b. Select Enabled.


    c. Check Allow inbound echo request.


    d. Click OK.

Almost done! The last step is to create a new inbound firewall rule and update the network list manager 
for unidentified networks.
1. From the menu tree, click Computer Configuration > Policies > Windows Settings > Security 
Settings > Windows Firewall with Advanced Security > Windows Firewall with Advanced 
Security > Inbound Rules.
2. Right-click on Inbound Rules and click New Rule.
3. Select Predefined.
4. Select Windows Remote Management from the list of services.
5. Click Next.
6. Uncheck the Public rule. Leave the Domain, Private rule checked.
7. Click Next.
8. Leaving the defaults, click Finish.
9. Right-click on the new rule and click Properties.
10. Click the Advanced tab.
11. Uncheck Private.
12. Click OK.
13. From the menu tree, click Computer Configuration > Policies > Windows Settings > Security 
Settings > Network List Manager Policies.
14. Right-click Unidentified Networks and click Properties.
15. Change the location type from Not configured to Private.
16. Click OK.
17. Close the Local Group Policy Editor window