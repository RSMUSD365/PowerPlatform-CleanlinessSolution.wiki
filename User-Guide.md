##### Table Of Contents  
[Solution Objective](#solution-objective) 

[Login and System Information](#login-and-system-information)

[Technology](#technology)

[Feedback Kiosk App](#feedback-kiosk-app)

[Employee App](#employee-app)

[Cleanliness Management](cleanliness-management)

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
  * Note: the conformation screen takes 10 seconds to return to the feedback input screen. This prevents customers from spamming inaccurate feedback 
  * Note: the bad feedback screen displays a different conformation scree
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
o	Julie, an employee at the RSM Super Store, has started her shift and opens the “Employee App” in the Microsoft Power Apps application on her phone to check the jobs she is assigned for the day
o	Julie is greeted on the Employee App home screen with the options “View My Jobs”, “View Unassigned Jobs”, “Provide Feedback”, and “Report an Issue”
o	She checks her jobs for the day on the My Jobs screen, noting that they must be done at different points throughout her shift as indicated on the label of each job.
o	After she completes her jobs, she is able to report an issue relating to something she encounters during her shift
o	She submits an issue and is returned to the Home screen
o	Julie then taps the “View Unassigned Jobs” button and sees the issue she submitted appears on the Unassigned Jobs screen, along with any other jobs from the day that have not been assigned to an employee by a manager
o	She can claim a jobs on this page, or return to the Home screen
o	From the Home screen, Julie selects “Provide Feedback” which takes her to the Feedback submission screen
o	Here she can submit feedback pertaining to something she encountered during her shift
o	On submission of feedback, Julie is returned to the Home screen
