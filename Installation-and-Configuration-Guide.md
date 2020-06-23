# Cleanliness Installation and Configuration Guide

### Required Technologies
* Microsoft Power Apps
* Microsoft Power Automate
* Microsoft Power BI
    * License: Power BI Pro

### Applications Installed with Solution
* Feedback Kiosk App - collect customer feedback at select areas throughout the store
* Employee App - employees view, claim & complete jobs as well as report incidents and provide feedback to the manager
* Management App - manage work areas, jobs and users with visibility over the current state of the store

## Power App Installation and Configuration Instructions
### 1. Install the solution into your environment
* Download the latest Cleanliness release package from GitHub

  * [Cleanliness_1_0_0_9_managed.zip](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/Cleanliness_1_0_0_9_managed.zip?raw=true)

  * [Cleanliness_1_0_0_10_unmanaged.zip](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/Cleanliness_1_0_0_10_unmanaged.zip?raw=true)


Note: an unmanaged solution can be edited and exported, while a managed solution can not be edited or exported, only add onto with other solutions. If you would like to learn more about which solution is right for you read Microsoft's [Introduction to Solutions](https://docs.microsoft.com/en-us/powerapps/developer/common-data-service/introduction-solutions#managed-and-unmanaged-solutions) documentation.

* Search for make.powerapps.com in a web browser and login with your licensed Power Apps account 
* Click Solutions in the left pane, and then click "Import" in the top pane

![Click Solutions](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CleanlinessSolution/master/docs/images/Install_1.png)

* Click 'Choose File'

![Choose File](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/ChooseFile.png)

Note: some warnings may display and will be resolved using this guide.
* Click Downloaded Solution File
* Click 'Next'
* Click 'Next'
* Click 'Import'

![Import](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Import.png)

* Click 'Close'

Cleanliness will now be a solution within your environments Power Apps > Solutions

## Define Security Roles and Share Applications with Users
* Cleanliness - Manager: will need access to all three applications
* Cleanliness - Employee: will need access to the Employee App & the Feedback Kiosk App

### 1. Add employees user accounts to their designated Security Roles

* Within the Cleanliness solution click the gear in the top right of Power Apps

![Power Apps Gear - Settings](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/PowerAps%20Gear.png)

* Click Advanced Settings
* Click the Settings drop down arrow and select Security
* Click Users
* Check the box for the user
* Click Manage Roles
* Select a Role Name and click Ok

### 2. Share applications with store employee and store manager user accounts, as noted in each security role
The manager will have to share every app with every user. An app can be shared with multiple users at one time. 
* Within the Cleanliness solution check the application you wish to share 
* Click Share in the top pane

![Share an App](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/ShareApp.png)

* Enter in the user name or email address of the user account to share the app with
* Check if you would like the user to be a Co-owner of the app
* Click Share

## Configure the Flows
Ensure the 4 flows of the Cleanliness solution are connected to the correct components:
* Send Push Notification for one-time Jobs
* Schedule Daily Jobs
* When a Job is Created, Create Tasks from the related Task Template
* Job Estimated Completion Time Calculation

### 1. Get the App ID for the Employee App
  * Search for make.powerapps.com in a web browser
  * Click Solutions
  * Click the Cleanliness solution
  * Click Employee App
  * On the detail screen copy the App ID, you will need it in the next section

![Copy App ID](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/CopyAppID.png)

### 2. Configure a connection for Send Push Notification for one-time Jobs
* Click to navigate back to the Cleanliness solution    
* Click to open the “Send Push Notification for one-time Jobs” flow 
* Click the Edit button on the Power Automate screen  

![Edit Flow 1](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/EditFlow_1.png)
  
* Click the + button on the Power Apps Notification connection

![Add Flow Connection](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/AddFlowConnection.png)

* For the Connection Name enter: Cleanliness Employee App
* For the Target application, enter in the App ID we copied earlier and click Create

![Name Flow Connection](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/NameFlowConnection.png)

* Configure the Common Data Service (current environment) by clicking the + symbol. The page will navigate away and refresh with both connectors showing as connected. This can be verified with a green check seen within the connection.
* Click Continue to complete the setup of the connections and then Save to finish configuring the Flow
* Close the window for the “Send Push Notification for one-time Jobs” to return to the Cleanliness solution screen
### 3. Edit the “Schedule Daily Jobs” flow and verify the connections are setup for Common Data Service (Current Environment)    
* Click to navigate back to the Cleanliness solution
* Click the “Schedule Daily Jobs” flow 
* Click Continue on the Connection screen; ensure the connection is within the current environment and the current environment is where the solution was imported to
  * The red arrow points to the current environment

![Current Environment](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/CurrentEnvironment.png)

  * If there is no connection, add a connection through the Edit button of the Connections screen (see above)
* Click Save on the Schedule Daily Jobs editor screen to finish configuring the flow
* Close the window for the “Schedule Daily Jobs” to return to the Cleanliness solution screen
### 4. Repeat the process of step 3 for the following flows
* When a Job is Created, Create Tasks from the related Task Template
* Job Estimated Job Completion Calculation

## Load Sample Data or Setup Master Data
All data will reside within the Cleanliness Management Application.
    
### 1.	Open the Cleanliness Management application
* Within the Cleanliness Solution find the Cleanliness Management Application
* Click the 3 ellipsis to the right of the apps 'Display Name' and select 'Play'

![Open Cleanliness Management](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Open%20Cleanliness%20Management.png)

### 2.	Configure the work Areas
* Navigate to the Area screen by selecting from the Site Map on the left

![Site Map](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/SiteMap.png)

To Load Sample Data into the system:

* Click [Sample Areas](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/Sample%20Areas.xlsx?raw=true) to download the excel file. Save the file to your desired location.

* Within the Cleanliness Management app, Click Import From Excel

![Import From Excel](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Import%20From%20Excel.png)

  * Click 'Choose File'
  * Select the downloaded file for import
  * Click Next
  * If you desire, Choose to 'Allow Duplicates and 'Review Mapping'
  * Click 'Finish Import'

To setup you own Master Data: 
* Click + New to create a new Area
* Enter the General Information about the Area
* Save and Close
### 3. Configure the Job Templates
* Click Job Templates from the site map on the left
* If you wish to use sample data import the excel file
  * Click [Sample Job Templates](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/Sample%20Job%20Templates.xlsx?raw=true)
to download the file below
  * Within the Cleanliness Management app, Click Import From Excel
  * Select the downloaded file for import
* To setup you own master data, click + New to create a new Job Template
* Enter in General information of the job
* Enter in Frequency Scheduling information to define when during the week the job will be performed
  * This set is critical, the “Schedule Daily Jobs” flow will use this information to determine when to create an instance of this Job Template and how many of them to create
* Save and Close 

_Note: Identical Jobs in different areas of the store must be created as separate Job Templates. (EX: two job templates must be created for washing windows at the front entrance and washing windows at a common area)_    

### 4. Configure the Template Tasks to fit your needs
* Click Task Templates from the site map on the left
* If you wish to use sample data import the excel file
  * Click [Sample Task Templates](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/Sample%20Task%20Templates.xlsx?raw=true)
to download the file below
  * Within the Cleanliness Management app, Click Import From Excel
  * Select the downloaded file for import
* To setup you own master data, click + New to create a new Task Template
* Enter in the General Information
  * Enter a Job Template ID, this links the Task Template  to a Job Template
* Enter in instructions associated with completing the task
* Insert an image, if desired
* Save and Close

_Note: Identical tasks for different jobs must be created as separate Task Templates. (EX: two task templates must be created for scrubbing windows at the front entrance and at the common area)_

## Configure Flows and Business Processes    

### 1. Run the Flow: "Generate Daily Jobs” to test creating daily Jobs from the Job Templates and Task Templates
* Click the “Schedule Daily Jobs” flow
* To set the flow to run automatically, click “Edit” on the Power Automate screen

![Edit Flow](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Edit%20Flow%20Schedule%20Daily%20Jobs.png)

* Open the “Recurrence” action to define the Interval, Frequency and Time of this flows schedule

![Recurrence](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Recurrance.png)

* To manually run the flow, click “Run” on the Power Automate screen

![Run Flow](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/RunFlow.png)

* Click “Run Flow” in the pane on the right
* Click “Done”

## Install Power BI

### 1. Grab your Power Apps Environment URL
* Search for make.powerapps.com in a web browser and log in
* Click the gear in the top right
* Click Admin Center
* Select your enrivonment
* Copy the Environment URL

![Environment URL](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Environment%20URL.png)

### 2. Install your data
* Download the [CleanlinessSolutionPowerBI.pbix](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/CleanlinessSolutionPowerBI.pbix?raw=true) file from GitHub 
* Double click the file to open in Power BI Desktop, and select 'Transform Data'

![Transform Data](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Transform%20Data.png)

* Select the URL query, and paste your environment URL into the Current Value box

![Select URL](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Paste%20URL.png)

* Select the rsm_CustomerFeedback & rsm_Area queries and click 'Edit credentials'

![Edit Credentials](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Edit%20Credentials.png)

* Sign in with your admin credentials, then click 'Close and apply'

![Close and Apply](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Close%20and%20Apply.png)

* Click 'Publish' and select a workspace

![Publish](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Publish.png)

### 3. Add the report to a Model Driven Dashboard
* Search for app.powerbi.com in a web browser, select the workspace you just published to, and click 'Reports'

* Click the Management Dashboard - Feedback report to open
* Select **File > Embed** and copy the https:// link

![Embed Power BI](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Embed%20Power%20BI.png)

* Search for make.powerapps.com and enter your environment
* Click the gear in the top right and then select 'Admin center'

![Admin Center](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Admin%20Center.png)

* Next select **Settings > Product > Features > Embedded content set Power BI visualization embedding** to On, then click Save and return to the Cleanliness solution
* Select the dashboard or add a new dashboard by selecting **New > Dashboard**
* Click Iframe

![Insert Iframe](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Iframe.png)

* Name and Label the Iframe
* Paste the https:// link that was copied from the embed link from app.powerbi.com
* Click Ok
* Save and Close the Dashboard Editor
* When you have returned to the Solution, click 'Publish all customization's' it the top banner

The Power BI Dashboard will now be viewable in the model driven app: Cleanliness Management