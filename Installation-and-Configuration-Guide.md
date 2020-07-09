# Cleanliness Installation and Configuration Guide

### Required Technologies
* Microsoft Power Apps
* Microsoft Power Automate
* Microsoft Power BI
    * License: Power BI Pro
    * Microsoft Power BI Desktop

### Applications Installed with Solution
* Feedback Kiosk App: collect customer feedback at select areas throughout the store
* Employee App: employees view, claim & complete jobs as well as report incidents and provide feedback to the manager
* Management App: manage work areas, jobs and employees with visibility over the current state of the store

## Cleanliness Solution Installation Instructions

### 1. Download the latest Cleanliness release package from GitHub

**Download a _.zip_ from Github**
* Click [Cleanliness Solution - Github](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution) _(open the link in a new tab)_
* Click Clone _(in green)_
* Click Download ZIP
  * A _PowerPlatform-CleanlinessSolution-master.zip_ of files from Github will download to your computer

![Github ZIP](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Github%20Solution%20Zip.png)

* Find the _PowerPlatform-CleanlinessSolution-master.zip_ file in your computers downloads and move it to the desired location on your computer
* Right click the .zip file
* Click 'WinZip'
* Click 'Unzip to Here'

![Unzip](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Unzip%20File.png)

A folder _PowerPlatform-CleanlinessSolution-master_ will appear in the location of the Unzip.

The following files will be used:
* _Cleanliness 1_0_0_12_managed.zip_: contains a managed version of the Cleanliness Solution and will use to import the solution to your Power Apps environment
* _Cleanliness_1_0_0_12_unmanaged.zip_: contains an unmanaged version of the Cleanliness Solution and will use to import the solution to your Power Apps environment
* _CleanlinessSolutionPowerBI.pbix_: will be used to import the structure of a Power BI report and the placed into the Cleanliness - Management Dashboard
* _Sample...csv_: files will be used to import sample data into the Cleanliness Management application

![Github Zip Files](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Github%20Zip%20Files.png)

### 2. Install the solution into your environment

* Login to [Power Apps](https://make.powerapps.com) with your licensed Power Apps account 

* Note the environment you are operating within, by viewing so in the top right of Power Apps

![Power Apps Environment](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Power%20APps%20Environment.png)

* Click Solutions in the left pane, and then click 'Import' in the top pane

![Click Solutions](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CleanlinessSolution/master/docs/images/Install_1.png)

Two types of solutions are available for download:
* Cleanliness_1_0_0_12_managed.zip
* Cleanliness_1_0_0_12_unmanaged.zip

An unmanaged solution can be edited but when the solution is deleted the individual components, such as an application, remain and are required to be individually deleted.

A managed solution cannot be edited and can only be added onto with the import of other solutions. When the solution is deleted all components are removed.

If you would like to learn more about which solution is right for you read Microsoft's [Introduction to Solutions](https://docs.microsoft.com/en-us/powerapps/developer/common-data-service/introduction-solutions#managed-and-unmanaged-solutions) documentation.

* Click 'Choose File'

![Choose File](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/ChooseFile.png)

_Note: some warnings may display and will be resolved using this guide_
* Find and open the folder _PowerPlatform-CleanlinessSolution-master_ that was unzipped from Github
* Select the .zip file for the type of solution to be imported
* Click 'Next'
* Click 'Next'
* Click 'Import'
* Click 'Close'

![Close Import Solution](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Close%20Import%20Solution.png)

Cleanliness will now be a solution within your environments Power Apps > Solutions

**How to Navigate to the Cleanliness solution:**
* Login to [Power Apps](https://make.powerapps.com)
* Select the environment the Cleanliness solution resides
  * Click the environment in the top right of Power Apps
  * Select from the environment list

![Select Environment](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Select%20Environment.png)

* Open 'Solutions' in the left pane of the Power Apps environment
* Click 'Cleanliness'

![Solution-Cleanliness](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Solution-Cleanliness.png)

## Define Security Roles and Share Applications with Users
* Cleanliness - Manager: will need access to all three applications
* Cleanliness - Employee: will need access to the Employee App & the Feedback Kiosk App

### 1. Add employees user accounts to their designated Security Roles

* Within the Cleanliness solution click the gear in the top right of Power Apps

![Power Apps Gear - Settings](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/PowerAps%20Gear.png)

* Click 'Advanced Settings'
* Click the 'Settings' drop down arrow and under 'System' select 'Security'
* Click 'Users'
* Check the box for the user
* Click 'Manage Roles'
* Select a 'Role Name' and click 'Ok'
* Close the 'Advanced Settings' tab in the web browser

![Security Roles](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Security%20Roles%20Users.png)

### 2. Share applications with store employee and store manager user accounts, as noted in each security role
The manager will have to share every app with every employees user account. An app can be shared with multiple users at one time. 

* Begin in the environment the Cleanliness solution resides
* Click 'Apps' in the left pane
* Click the ellipses (...) of the app you wish to share
* Click 'Share'

![Share an App](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/2020-06-24%2010_57_31-.png)

* Enter in the user name or email address of the user account to share the app with
  * Multiple users can be entered here
* Check if you would like the user to be a Co-owner of the app
* Click 'Share'

Another method of sharing is to share the apps within the solution. To do so:
* Enter the Cleanliness solution
* Click the app you with to share, the details of the app will open
* Select 'Share' in the top pane

![ShareApp](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/ShareApp.png)

* Enter in the user name or email address of the user account to share the app with
  * Multiple users can be entered here
* Check if you would like the user to be a Co-owner of the app
* Click 'Share'

## Configure the Flows
Ensure the 4 flows of the Cleanliness solution are connected to the correct components:
* Send Push Notification for one-time Jobs
* Schedule Daily Jobs
* When a Job is Created, Create Tasks from the related Task Template
* Job Estimated Completion Time Calculation

### 1. Get the App ID for the Employee App
  * Login to [Power Apps](https://make.powerapps.com)
  * Navigate to the Cleanliness solution
  * Click Employee App
  * On the detail screen copy the App ID, you will need it in the next section

![Copy App ID](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/CopyAppID.png)

### 2. Configure a connection for Send Push Notification for one-time Jobs
* Begin in the Cleanliness solution    
* Click to open the “Send Push Notification for one-time Jobs” flow 
* Click the Edit button on the Power Automate screen  

![Edit Flow 1](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/EditFlow_1.png)
  
* Click the + button on the Power Apps Notification connection

![Add Flow Connection](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/AddFlowConnection.png)

* For the Connection Name enter: Cleanliness Employee App
* For the Target application, enter in the App ID we copied earlier and click Create

![Name Flow Connection](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/NameFlowConnection.png)

* Configure the Common Data Service (current environment) by clicking the + symbol; The page will navigate away and refresh with both connectors showing as connected
  * This can be verified when a green check is seen within the connection
  * If the page does not refresh you will need to 'Sign In' with your licensed Power Apps account
* Click 'Continue' to complete the setup of the connections

![Flow Continue Verify](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Flow%20Continue%20%26%20Verify.png)

* Click 'Save' to finish configuring the Flow
* Return to the previous screen
* Refresh the browser
* Click 'Turn On'
  * If 'Turn Off' is displayed that means the flow is already on

![Flow On](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Flow%20On.png)

* Verify a connection has been made by viewing the account in Connections
  * The account should be the same as the account you logged in and downloaded the solution with

![Verify Connection](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Verify%20Flow%20Connection.png)

* Close the tab for the “Send Push Notification for one-time Jobs”

### 3. Configure a connection for the  “Schedule Daily Jobs” flow   
* Begin in the Cleanliness solution
* Click the “Schedule Daily Jobs” flow 
* Establish a connection with the Current Environment
  * An established connection can be seen in the red box below
  * The current environment is indicated by the red arrow
* If there is a connection present, navigate back to the Cleanliness Solution and move to step 4 
* If there is no connection present, continue onto the next step 

![Connected Flow](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/CurrentEnvironment.png)

* Click 'Edit'
* Configure the Common Data Service (current environment) by clicking the + symbol
   * If the page does not refresh you will need to 'Sign In' using your account information
   * If there is a green check mark that means the connection has been established
* Click 'Continue'
* Click 'Save'
* Return to the previous page
* Refresh the browser
* Click 'Turn On', if the flow is already on move to the next step 
* Verify the connection was established by viewing Connections
  * The account should be the same as the account you logged in and downloaded the solution with 
* Close the window for the “Schedule Daily Jobs” to return to the Cleanliness solution screen
### 4. Repeat the process of step 3 for the following flows
* When a Job is Created, Create Tasks from the related Task Template
* Job Estimated Job Completion Calculation

Before moving into the next section confirm all flows have been turned on

## Load Sample Data or Setup Master Data
All data will be set up within the Cleanliness Management application.

_Note: If the sample data does not immediately appear, wait and refresh the web page. If no data appears attempt the import again._

### 1.	Open the Cleanliness Management application
* Within the Cleanliness Solution find the Cleanliness Management model driven app

If you installed a managed solution:
* Click 'Cleanliness Management' to launch the app designer
* Click 'Play' in the top right

![Play - App Designer](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Play%20Model%20from%20App%20Designer.png)

If you installed an unmanaged solution:
* Click the 3 ellipsis to the right of the apps 'Display Name' and select 'Play'

![Open Cleanliness Management](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Open%20Cleanliness%20Management.png)

### 2.	Configure the work Areas
* Navigate to Areas by selecting from the Site Map on the left

![Site Map](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/SiteMap.png)

**To Load Sample Data into the system:**
* Click the drop down of Import From Excel & click Import from CSV

![Import From Excel](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Import%20From%20Excel.png)

* Click 'Choose File'
* Open the _PowerPlatform-CleanlinessSolution-master_ folder from the unzip location you downloaded form Github and select the _Sample Area.csv_
* Click 'Next'
* Click 'Review Mapping'
* Map the 'Source Fields' Name & Description  
* Map the '(Do Not Modify)' fields to 'Ignore'

![Do Not Modify](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Do%20Not%20Modify%20-%20CSV.png)

* Click 'Finish Import'

**To setup you own Master Data:**
* Click + New to create a new Area
* Enter the General Information about the Area
* Click 'Save and Close'
### 3. Configure the Job Templates
The Job Templates data is used by the flow 'Schedule Daily Jobs' to create instances within the Jobs entity. To run the flow, data will need to be input into Job Templates.
* Click Job Templates from the site map on the left

**To Load Sample Data into the system:**
* Click the drop down of Import From Excel & click Import from CSV
* Click 'Choose File'
* Open the _PowerPlatform-CleanlinessSolution-master_ folder from the unzip location you downloaded form Github and select the _Sample Job Templates.csv_
* Click 'Next'
* Click 'Review Mapping'
* Map the 'Source Fields' to match the image below
* Map the 'Reoccurs Every X Minute'
* Map the '(Do Not Modify)' fields to 'Ignore'

![Job Template Mapping](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Job%20Templates%20Mapping.png)

* Click 'Finish Import'

**To setup you own Master Data:** 
* Click + New to create a new Job Template
* Enter in General information of the job
* Enter in Frequency Scheduling information to define when during the week the job will be performed
  * This set is critical, the “Schedule Daily Jobs” flow will use this information to determine when to create an instance of this Job Template and how many of them to create
* Save and Close 

_Note: Identical Jobs in different areas of the store must be created as separate Job Templates. (EX: two job templates must be created for washing windows at the front entrance and washing windows at a common area)_    

### 4. Configure the Template Tasks to fit your needs
* Click Task Templates from the site map on the left

**To Load Sample Data into the system:**
* Click the drop down of Import From Excel & click Import from CSV
* Click 'Choose File'
* Open the _PowerPlatform-CleanlinessSolution-master_ folder from the unzip location you downloaded form Github and select the _Sample Task Templates.csv_
* Click 'Next'
* Click 'Review Mapping'
* Map the 'Source Fields' to match the image below
* Map the '(Do Not Modify)' fields to 'Ignore'

![Task Template Mapping](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Task%20Template%20Mapping.png)

* Click 'Finish Import'

_Note: the data has import without images for each task_

Add an image to a task:
* Select a Task

_Note: task templates with the same name, such as "Clean Sinks" are different tasks and need to be edited separate_

![Identical Tasks - Clean Sinks](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Clean%20Sinks%20-%20Image.png)

* Set 'Image Disabled' to No
* Select 'Upload Image'

![Upload a Task Image](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Task%20-%20Upload%20Image.png)

* Choose the image you would like to upload
  * 5 samples images have been included in the _PowerPlatform-CleanlinessSolution-master.zip_ from Github
  * The images are prefixed with _Sample -....jpg_
* Save and Close

_Note: if the image does not appear the first time, refresh the page_

**To setup you own master data**
* Click + New to create a new Task Template
* Enter in the General Information
  * Enter a Job Template ID, this links the Task Template  to a Job Template
* Enter in instructions associated with completing the task
* Insert an image, if desired
* Save and Close

_Note: Identical tasks for different jobs must be created as separate Task Templates. (EX: two task templates must be created for scrubbing windows at the front entrance and at the common area)_

### 5.	Configure the feedback data
The Feedback data is used to make the Power BI graphs. To see the Power BI visuals data will need to be input into Feedbacks.
* Navigate to the Feedback screen by selecting from the Site Map on the left
  * Select the Approved Feedback view from the drop down

![Approved Feedback](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Approved%20Feedback.png)

**To Load Sample Data into the system:**
* Click the drop down of Import From Excel & click Import from CSV
* Click 'Choose File'
* Open the _PowerPlatform-CleanlinessSolution-master_ folder from the unzip location you downloaded form Github and select the _Sample Feedback Data.csv_
* Click 'Next'
* If you desire, Choose to 'Allow Duplicates'
* Click 'Review Mapping'
* Map the 'Source Fields' to match the image below
* Map the '(Do Not Modify)' fields to 'Ignore'

![Feedback Mapping](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Feedback%20CSV.png)

* Click 'Finish Import'

_Note: Typically, Feedback Data will be generated from customer in the Feedback Kiosk App and from employees from the Employee App_

## Configure Flows and Business Processes    
* Navigate to the Cleanliness Solution

### 1. Run the Flow: "Generate Daily Jobs” to test creating daily Jobs from the Job Templates and Task Templates
* Click the “Schedule Daily Jobs” flow

![Schedule Daily Jobs](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Cleanliness%20Schedule%20Daily%20Jobs.png)

* To set the flow to run automatically, click “Edit” on the Power Automate screen

![Edit Flow](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Edit%20Flow%20Schedule%20Daily%20Jobs.png)

* Open the “Recurrence” action to define the Interval, Frequency and Time of this flows schedule

![Recurrence](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Recurrance.png)

* To manually run the flow, click “Run” on the Power Automate screen

![Run Flow](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/RunFlow.png)

* Click “Run Flow” in the pane on the right
* Click “Done”

View the Jobs generated by the Flow in 'Cleanliness Management' app. The jobs can be assigned to employees through the Management Dashboard  

![Schedule Flow Success](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Schedule-Flow-Success.png)

## Install Power BI
Before you can complete this section ensure [Microsoft Power BI Desktop](https://powerbi.microsoft.com/en-us/downloads/) is installed on your computer

### 1. Grab your Power Apps Environment URL
* Begin in the environment the Cleanliness solution resides
* Click the gear in the top right
* Click 'Admin Center'
* Select your environment
* Copy the Environment URL
* Return to the Cleanliness Solution

![Environment URL](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Environment%20URL.png)

### 2. Install your data
* Download the [CleanlinessSolutionPowerBI.pbix](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/CleanlinessSolutionPowerBI.pbix?raw=true) file from GitHub 
* Open the downloaded file in Microsoft Power BI Desktop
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

### 3. Add a Personal Power BI Dashboard
* Open [Power BI](https://app.powerbi.com) in a web browser, select the workspace you just published to, and click 'Datasets'
* Find CleanlinessSolutionPowerBI
* Click the ellipses and select 'Settings'
* Under Scheduled refresh, set “Keep your data up to date” to On, set “Refresh frequency” to Daily, then select Apply

![Schedule Refresh](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Schedule%20Refresh.png)

* Return to the workspace and click 'Reports'
* Click the CleanlinessSolutionPowerBI to open the report
* Open the 'Avg Feedback' tab

![Average Feedback Tab](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Avg%20Feedback%20Tab.png)

* Select 'Pin a live Page'

![Pin a live Page](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Pin%20a%20live%20Page.png)

* Check 'New Dashboard'
* Name the Dashboard, note the name for future steps
* Click 'Pin live'

_You will have an option to go to the dashboard if you would like, otherwise return to the CleanlinessSolutionPowerBI report_

* Select the 'Area Distribution' tab
* Click 'Pin a live Page'
* Check 'Existing dashboard'
* Select the dashboard create in the steps above from the 'Select existing dashboard'
* Click 'Pin live'

_To view the dashboard return to the workspace and click 'Dashboards', then select the dashboard_

* Login to [Power Apps](https://make.powerapps.com) and enter the environment where the Cleanliness solution resides
* Click the gear in the top right and then select 'Admin center'

![Admin Center](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Admin%20Center.png)

* Next select **Settings > Product > Features > Embedded content set Power BI visualization embedding** to On
* Click 'Save' 

* Navigate to the Cleanliness solution within [Power Apps](https://make.powerapps.com)
* Open 'Solutions' in the left pane of the Power Apps environment
* Click 'Cleanliness'

![Solution-Cleanliness](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Solution-Cleanliness.png)

* Find the model-driven app 'Cleanliness Mangement'
* Click 'Cleanliness Management' to launch the app designer
* Click 'Play' in the top right

![Play - App Designer](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Play%20Model%20from%20App%20Designer.png)

The app will open and display the following page:

![Cleanliness Management App](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Cleanliness%20-%20Management%20App.png)

* Click 'New'
* Click 'Power BI Dashboard'
* When the 'Power BI Dashboard Properties' pop up display's select the workspace and dashboard you created in [Power BI](https://app.powerbi.com)
* Click 'Save' 

You have now created a personal Power BI dashboard for the Cleanliness - Management application

* To filter the Power BI dashboard tiles select the name of the tile and a window will open where filtering is allowed
* When you have returned to the Solution, click 'Publish all customization's' it the top banner

## Test Cleanliness Solution

To run an application:
* Login to [Power Apps](https://make.powerapps.com)
* Select the environment the Cleanliness solution resides
* Navigate to the Cleanliness solution
* Find the application you wish to run and select the ellipses (...) next to it
* Click 'Play'

![Play App](https://github.com/RSMUSD365/PowerPlatform-CleanlinessSolution/blob/master/docs/images/Play%20Feedback%20Kiosk.png)

_Feedback Kiosk App_
* Create Feedback for a select work area
* Approve the feedback was collected in the 'Cleanliness Management' App - Feedbacks

_Cleanliness Management_
* Assign Jobs to employees in the Dashboard view 'Unassigned Jobs Today'- Assuming the flow 'Schedule Daily Jobs' has been run
* Filters the Power BI Graphs to view feedback by each work area
* Setup a work area
* Setup a Job Template
  * Input Frequency Scheduling for the Job Template
  * Create and Assign Tasks Templates to the Job Template 

_Employee App_
* View Unassigned Jobs, Claim a Job and then complete the job in 'View My Jobs'
* Report an Issue to the Manager
  * Confirm the issue has been submitted by observing it in 'Unclaimed Jobs'
* Provide Feedback on a select area of the store
  * View the feedback in the in the 'Cleanliness Management' App