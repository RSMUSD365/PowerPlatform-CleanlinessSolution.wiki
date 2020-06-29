##### Table Of Contents  
[Solution Objective](#solution-objective) 

[Login and System Information](#login-and-system-information)

[Technology](#technology)

[Feedback Kiosk App](#feedback-kiosk-app)

[Employee App](#employee-app)

[Cleanliness Management](#cleanliness-management)

## Solution Objective
Many employers and employees are eager to get back to work but serious health concerns still remain. Consumers want to know that stores they are entering are taking the necessary precautions to keep them safe. Employees also want to know that the stores they work in are safe and their employers are taking the necessary precautions.
To address this challenge, RSM has developed Cleanliness by RSM, is essential to bring peace of mind to employees and customers. The following 3 application were developed:
* Feedback Kiosk App
* Employee App
* Cleanliness Management

## Login and System Information

**Microsoft Power Apps:** https://powerapps.microsoft.com/en-us/
_Users can navigate to the solution and following applications from the Power Apps link_

**Microsoft Power Automate**
_Users can navigate to Microsoft Power Automate by entering the Cleanliness solution within Power Apps and search for solutions with the type flow_

**Microsoft Power BI:** https://app.powerbi.com/home
_Users can navigate to Microsoft Power BI through the website above. Also, they can download the Power BI Desktop application. Within the desktop application they can connect to the Power Apps Common Data Service, create dashboard and reports and publish them to the Power BI website_

## Technology
![Technology used in the solution.](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CleanlinessSolution/master/docs/images/Power%20Apps%20MSFT%20Cleanliness%20App%20User%20Guide%20Technology.png)

## Feedback Kiosk App
### Objective
  * Allow a manager of a store to measure their customers satisfaction of their cleanliness without disruption their shopping experience
  * Allow quick set up that any employee within the store can perform
  * Gather real time feedback in order to create management insights on customer satisfaction

### Scenario
  * A manager of a store wants to make sure that each department in their store is meeting consumer standards
  * Kiosks are set up in select areas of the store where customers can quickly input their feedback on the cleanliness of the area as they pass through the store
    * A timer displays a confirmation screen of their submission
    * The confirmation screen displays for 10 seconds to prevent a customer from spamming feedback entry
  * Customers are able to view the time the department was last cleaned & next cleaned
    * This provides the customer with assurance that the store is making a conscious effort to keep customers safe
  * The manager is then able to view submitted feedback and approve this data for their dashboard analytics
    * The reason for the approval step is to prevent any false data from being shown in their dashboard, where they will use data to make decisions
    * For example, say a child can view the Kiosk and enjoys playing with the interface. After their parents find them, they have submitted 20 records of feedback
  * The management dashboard provides a report on what areas are in need of attention as live updates are pulled into her management application

### Use Case
#### _Set up App/Homepage (Manager or Employee)_
1.	Open the App
2.	In the homepage, select a department where the kiosk where reside in the store for feedback collection
3.	Once the department is selected, click the button to start collecting customer feedback
#### _Feedback Input (Customer)_
1.	Customer approaches kiosk
2.	Customer reads the prompt to understand where they are providing feedback
3.	Customer notes the Next Cleaned and Last Cleaned times
  * This allows the store to display the effort they are taking to keep their customers and employee safe
  * If there is no scheduled cleaning for the area the Next Cleaned will display “To Be Scheduled”
4.	Select one of three feedback options (Good, Ok, Bad)
  * View the conformation message provided
  * Note: the conformation screen takes 10 seconds to return to the feedback input screen
    * This prevents customers from spamming inaccurate feedback 
    * The bad feedback screen displays a different conformation scree
5.	The customer moves on to continue shopping
#### _Exit (Manager or Employee)_
1.	Exit the Survey Collection screen
  * Select the green bar of the banner
    * An invisible button is hidden there which will navigate the application back to the homepage
    * The purpose of this is to hide the ability to navigate away from the screen from customers
2.	Exit the application
  * In the homepage, click the white ‘X’ in the top right corner of the app, this will close the app

_Note: The executor of this scenario should understand cases and be able to explain what functionality user can setup and implement with cases_


## Employee App
### Objective
  * Leverage Microsoft Power Apps to give employees in the retail space an efficient way to track their daily jobs, claim unassigned jobs, provide feedback, and report issues
  * Streamline cleanliness by providing employees with handheld access to daily jobs and utilizing real-time updates among store’s entire employee network

### Scenario
  * Julie, an employee at the RSM Super Store, has started her shift and opens the “Employee App” in the Microsoft Power Apps application on her phone to check the jobs she is assigned for the day
  * Julie is greeted on the Employee App home screen with the options “View My Jobs”, “View Unassigned Jobs”, “Provide Feedback”, and “Report an Issue”
  * She checks her jobs for the day on the My Jobs screen, noting that they must be done at different points throughout her shift as indicated on the label of each job.
  * After she completes her jobs, she is able to report an issue relating to something she encounters during her shift
    * She submits an issue and is returned to the Home screen
  * Julie then taps the “View Unassigned Jobs” button and sees the issue she submitted appears on the Unassigned Jobs screen, along with any other jobs from the day that have not been assigned to an employee by a manager
    * She can claim a jobs on this page, or return to the Home screen
  * From the Home screen, Julie selects “Provide Feedback” which takes her to the Feedback submission screen
    * Here she can submit feedback pertaining to something she encountered during her shift
    * On submission of feedback, Julie is returned to the Home screen

### Employee Use Case (Non-Technical)
#### _View My Jobs_
_Shows all jobs assigned to the current user_
1.	From the home screen, select the “View My Jobs” button
2.	At the top of the screen, the ‘Filter’ dropdown allows the user to select a specific job type or view all jobs.
  * Clicking on the dropdown shows 3 options: All jobs, Cleaning jobs, or Inspection jobs
  * Selecting an option in the dropdown will change the jobs that appear on the screen
3.	Clicking on a job takes you to the job's tasks
  * Users will check tasks off as they are completed
  * Users can view a task's detailed instructions and its image, if applicable
  * If user completes some but not all tasks on a job, clicking the "Save Job" button will return them to the My Jobs page and the job's status will change to "In Progress"
  * If user completes all tasks on a job, clicking the "Complete Job" button will return them to the My Jobs page, the job's status will change to "Complete", and this job will disappear from the list
4.	User can click the refresh button at any time to refresh the data
5.	If all jobs are complete, clicking View Unassigned jobs will take the user to the Unassigned Jobs screen
6.	User can click the ‘Home’ icon in the top left corner to return to the home screen
#### _Report an Issue_
_Employees can report an issue that they encounter while they are working_
1.	From the home screen, select the “Report an Issue” button
2.	In the “Area Affected” dropdown, select the area in which the issue occurred 
3.	Enter a name for the issue along with a short description of the issue
4.	Pressing "Submit Issue" will submit the form
  * If it is successful, it will display a success message and return to the Home Screen
  * If it is not successful, it will display an error message - any required field that is not filled will show an error as well
5.	This job will now appear on the Unassigned Jobs screen
6.	User can click the ‘Home’ icon in the top left corner to return to the home screen
  * This will reset the form and any issue that has not been submitted will be deleted

#### _View Unassigned Jobs_
_Shows all jobs not currently assigned to a current user_
1.	From the home screen, select the “View Unassigned Jobs” button
2.	User can claim a job by click the "+" or the "Claim Job" label
  * Opens a modal confirming that they have claimed the job
    1.	Pressing “View My Jobs” will send user to the My Jobs screen
    2.	Pressing “Go to this Job” will send user to Task Screen for respective job
3.	User can click the refresh button at any time to refresh the data
4.	User can click the ‘Home’ icon in the top left corner to return to the home screen
#### _Provide Feedback_
_Employees can provide feedback on something they experience/see in the store_
1.	From the home screen, select the “Provide Feedback” button
2.	In the “Area Affected” dropdown, select the area for which you are providing feedback
3.	In the “Feedback Rating” dropdown, select the rating you would like for this feedback
  * The dropdown has three options: Good, Ok, and Bad
4.	Pressing "Provide Feedback" will submit the form
  * If it is successful, it will display a success message and return to the Home Screen
  * If it is not successful, it will display an error message - any required field that is not filled will show an error as well
5.	User can click the ‘Home’ icon in the top left corner to return to the home screen
  * This will reset the form and any feedback that has not been submitted will be deleted

### Employee Use Case (Technical)
1.	Selecting a job and checking a task on the task screen
My Jobs > Select a job > Checking a task updates the task on the job in CDS – statuscode: “Complete”
2.	Selecting a job and unchecking a task on the task screen
My Jobs > Select a job > Unchecking a task updates the task on the job in CDS – statuscode: “Incomplete”
3.	Selecting a job and completing all tasks on the task screen
My Jobs > Select a job > Completing all tasks and clicking “Complete Job” button updates the job in CDS – statuscode: “Complete”, statecode: “Inactive”
4.	Claiming a job on the ‘Unassigned Jobs’ screen
Unassigned Jobs > Claiming a job updates the job in CDS – assignedto: current user
5.	Submitting an issue on the ‘Report an Issue’ screen
Report an Issue > Submitting an issue creates a new Job record based on form inputs (will be unassigned because the assignedto field is blank) frequencytype: “One Time” and jobtype: “Cleaning”; a task will also be created where jobid is the newly created Job
6.	Submitting feedback on the ‘Submit Feedback’ screen
Submit Feedback > Submitting feedback creates a new Feedback record based on form inputs

_Note: The executor of this scenario should understand cases and be able to explain what functionality user can setup and implement with cases_

## Cleanliness Management

### Objective
  * Allow a manager to create, edit and delete work areas, jobs and their associated tasks within their store
  * Generate a daily work schedule of jobs 
  * Assign employees jobs, with associated tasks
  * Allow a manager to view real time analytics on jobs performed as well as customer and employee feedback 

### Scenario
  * A store is reopening their doors for the first time after months being closed during months of nationwide lockdown due to the COVID-19 virus
  * Employees want to return to work and customers want to shop but they both have concerns about their safety and want to know if the store is taking the necessary precaution to keep them safe
    * To understand how safe their customers and employees of the store feel the manager a method to collect customer and employee feedback
  * New company wide cleaning policies are in place, therefore a manager must be able to create a list of jobs to meet the new policy requirements
    * Jobs to meet the standards of a store will reoccur at different intervals, the manager must be able to define this for each job
    * Jobs can have multiple tasks associated with them, the manager needs to be able to define the tasks required to complete a job
    * If an employee in not familiar with a job or task instructions can be provided within the task to aid the employee
    * Jobs must be created to meet the requirements in every work area of the store
  * The manager requires a scheduling engine that leverages the list of jobs and their recurrence to create a daily schedule
    * The manager will then be able to assign employees to each job
    * Employees will mark if they completed their job
  * In an event where urgent action is required by the store the manager is able to create and assign a jobs to an employee
    * Employees are notified by a message sent to their phone when a new job has been assigned to them
  * In order to ensure new policies are met and the people in the store feel safe the manager must have visibility over customer and employee feedback and if these jobs were completed

### Use Case
1.	Open the Cleanliness Management application
  * Our store location has an initial cleanliness plan which we plugged into Cleanliness solution
#### _Setup Work Areas_
During the COVID-19 Pandemic cleanliness is an even more critical topic and we need to have transparency around the store.
1.	The app will open up to the Cleanliness – Manager Dashboard
2.	In the site map, on the left, select Areas
  * We have organized our plan around six physical Areas you see on screen
3.	Setup a new Area by clicking New, and providing a name and description
4.	Select Save & Close to save the new Area and navigate back to the list of Areas

#### _Setup Job Templates_ 
The next part of our cleanliness strategy is to configure how we plan to clean and monitor each of our Areas. 
1.	Select Job Templates from site map of the Cleanliness Manager application
  * A Job Template defines where to clean, what must be done, how often to schedule the work
  * Here we have all the Job Templates we've created to keep our retail space clean and tidy
2.	Select the Sanitize Surfaces (Job Template)
  * Let me pick one so you can see how to configure the reoccurrence and scheduling for each job as well as the individual tasks of the job
3.	Scroll down to the Frequency Scheduling section
  * Here the manager is able to define the recurrence of the job by selecting the frequency type and days of the week the job will run on
  * Like I mentioned earlier, a Job Template is really the blueprint for our jobs 
  * Every day before we open, a job creating engine will use the data in our Job Templates to create individual jobs to be assigned and completed
4.	Scroll down to the Task Templates
  * Here we have the individual tasks that must be completed before the job can be marked as done
  * New Tasks can be added by selecting New Task Template
5.	Select Save & Close to save the Job Template and navigate back to the list of Job Templates

#### _Day to Day Management_
Now that we've covered the setup, let’s discuss day to day management.
1.	Select Dashboard from the site map
  * This is configurable and has been prioritized my dashboard to prioritize daily job assignments
2.	View the list Unassigned Jobs Today
  * We have made unassigned jobs list actionable so I can quickly assign one job anyone on my team
  * Select within the Assigned To cell to enter in the name of the employee you wish to assign the job
  * This will make the job visible in the Employee Apps' My Jobs area
3.	View the bar chart All Jobs Today
  * The bar chart helps a manger review who has most of the work today, and the amount of unassigned jobs still to be assigned
4.	View the list Pending Feedback
  * The other import part of being a manger is reviewing and approving feedback
  * From the pending feedback screen, we can approve or reject feedback
  * Select within the Manager Approval cell to set the feedback to Approved or Denied
  * Most of the time I’m going approve it, but in the case where we might have abuse of a customer feedback kiosk or fishy data, we might want to not include it in our reporting
5.	View the Power BI graphs
  * Viewing the feedback from today (6/15) it looks like the Common Area has a lot of negative feedback
  * To adapt, we can adjust our cleaning frequency of job within that area to make sure customer have a positive experience entering the store
  * I can adjust my schedule by going to Job Templates > Surfaces and adjust the frequency from 60 to 30 minutes essentially doubling the amount of time we're focusing on the front entrance

_Note: The executor of this scenario should understand cases and be able to explain what functionality user can setup and implement with cases_


