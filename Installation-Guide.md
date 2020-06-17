#Overview
1. Download the latest solution from the [repository](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution)
2. Edit the flows - 
3. Verify connections step.
![Verify the Power Automate connections for App Notifications and CDS](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/pa-push-notifications-connections-verified.jpg?raw=true)

## Required Licenses
* Microsoft Power Apps
* Microsoft Power BI

## Installation and Configuration Instructions
1. Download the latest Cleanliness release package from GitHub
2. Install the solution into your environment
    1. Navigate to [make.powerapps.com](make.powerapps.com) and login with your licensed Power Apps account 
    2. Click Solutions in the left pane
    3. Click Import in the top pane  
    4. Click Choose File
    5. Click Downloaded Solution File
    6. Click Next
    7. Click Next
    8. Click Import
    9. Click Close
3. Get the App ID for the Employee App
    1. Navigate to [make.powerapps.com](make.powerapps.com)
    2. Click Solutions
    3. Click the Cleanliness solution
    4. Click Employee App
    5. On the detail screen copy the App ID, you will need it in the next section

Define Security Roles and Share with Users
1.	Add users to the Security Roles: Retail Managers or Retail Employees
    a.	Within the Cleanliness solution click the gear in the top right of Power Apps
    b.	Click Advanced Settings
    c.	Click the Settings drop down arrow and select Security
    d.	Click Users
    e.	Check the box for the user
    f.	Click Manage Roles
    g.	Select a Role Name and click Ok
2.	Share the Employee App and Feedback Kiosk App with your employee's user accounts
    a.	Within the Cleanliness solution select the application you wish to share 
    b.	Click Share in the top pane
    c.	Enter in the user name or email address of the user account to share the app with
    i.	Check if you would like the user to be a Co-owner of the app
    d.	Click Share

