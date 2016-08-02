	1. Install MeteorJs from meteor.com
	2. Install Qlik Sense
	3. Setup header auth
		a. Insert proxy whitelist (see ipconfig of the server and ensure you put in DNS hostname and IP adres)
		b. Link to proxy service		
		a. Make sure you link the virtual proxy to an engine
	4. Create a meteor virtual proxy (make sure you point to the SSO route!, see below), just change 2008ENT with the name of your meteor server host.
		a. 
	5. The end result must be like this
		a. 
	6. Create user Qlik with root admin access
	7. Make sure you insert the external hostname, ip adres of the server as well as the internal ones.
		
	8. Setup license access rules off course. (this a normal login with this user first)
		a. 
	9. Setup the environment variables in settings-development.json or settings-production.json files
	10. Create a folder local certificates (meteor tries to load the exported certificates from QMC) in a specific folder. Export them without password in PEM format. Ensure you put the name of the machine where meteor runs. (check: windows command prompt, type hostname)
	11. Ensure you server starts up meteor when the server starts 
	• After you moved meteor to another machine (or you did a fresh github clone), you should
		○ Reconfigure semantic
			§ Stop meteor (press control C 2x, or close the command window)
			§ Remove the .custom.semantic.json
			§ Restart meteor, this will ensure all semantic things work again
		○ Go to the project root (QRSMeteor)
			§ Start command window
			§ Meteor npm install --save
	
	1. (Optional for the citybike demo) Install the cityBike extension from Patrick. And specify the correct /meteor/ proxy in the config object of the div tag.
		a. 

***

	
* * Issues?
	Try if you can connect to server/hub, if not check you proxy whitelist
* * * 		○ Use the name or the server you use to connect the hub. If you go to http://server.com, then server.com should be in your proxy whitelist. (because there your virtual proxy runs)
* * * 	• License assigned to users?
* * * 	• Proxy and engine attached to Virtual Proxy?
* * * 		○ 
* * * 	• Is it active?
* * * 	• Security rules ok? (see if you can login in the hub, and see and open your app)
* * * 		○ Ensure the user you login with has access to the hub, stream and app. Test this with the audit function in the security rules
* * * 		○ Create the Z rules (from the example vm)
* * * 		○ Create local admin users (display_QMC etc)

###Sense Web integration# # # 
## Issues?
	• Try if you can connect to server/hub, if not check you proxy whitelist
		○ Use the name or the server you use to connect the hub. If you go to http://server.com, then server.com should be in your proxy whitelist. (because there your virtual proxy runs)
	• License assigned to users?
	• Proxy and engine attached to Virtual Proxy?
	• Is it active?
	• Security rules ok? (see if you can login in the hub, and see and open your app)
		○ Ensure the user you login with has access to the hub, stream and app. Test this with the audit function in the security rules
		○ Create the Z rules (from the example vm)
		○ Create local admin users (display_QMC etc)


Create local admin and QMC-Display users
	
	1. Create user qlik with password *****
	2. Create a security rules to give the API user access to Sense,
	3. Assign role to user
