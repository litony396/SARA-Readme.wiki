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