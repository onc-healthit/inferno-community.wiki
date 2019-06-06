These instructions describe how to use Inferno with the FHIR Sandbox provided by SITE. 

* [Step 1: Discovery & Registration](#step-1-discovery-&-registration)
* [Step 2: Standalone Patient App](#step-2-standalone-patient-app)
* [Step 3: EHR Practitioner App](#step-3-ehr-practitioner-app)
* [Step 4: Data Access](#step-4-data-access)

To start, go to [Inferno](https://inferno.healthit.gov/inferno/), scroll to the bottom of the page and select "SITE FHIR Sandbox" from the preset vendor configurations. 
index_page


## Step 1: Discovery & Registration

a. Click "Begin."
insert index_page

b. Click "Start" on the Discovery and Registration page. 
insert dr_home

c. In the pop-up, notice that the "Client ID" and "Client Secret" fields have already been filled in. Click "Execute."
insert dr_pop

d. After the tests have completed running, you may click on the "Show Details" button for any of the tests to see more information about them. When you are ready to continue, click on "Standalone Patient App" at the top of the page. 
insert dr_complete

## Step 2: Standalone Patient App

a. Click "Start" on the Standalone Patient App page.
insert spa_home

b. In the pop up, all of the fields should already be filled in. Scroll to the bottom of the pop-up and click "Execute."
insert spa_pop

c. Inferno will ask you for permission to be redirected to an external website. Click "Continue."
spa_ext

d. Inferno will redirect you to the login page for the SITE FHIR Server. Use the demo username and password to login. 

Username: demouser Password: Demouser1!
spa_login

e. Click "Allow" to let Inferno have access to the requested scopes. 
spa_allow

f. Click on any patient name to select them for the test. 
spa_patient

g. After the tests have completed running, click on "EHR Practitioner App" to continue. 
spa_complete

## Step 3: EHR Practitioner App

a. Click "Start" on the EHR Practitioner App page. 
ehr_home

b. Scroll to the bottom of the pop up and click "Execute."
ehr_pop

c. The pop up "Waiting at LAUNCH URI" should appear. In a separate tab, go to the [SITE FHIR Server Website](https://fhir.sitenv.org/secure/). 
ehr_wait

d. Ensure that the FHIR Server is on version DSTU2, and click on "Login."

e. Login with the same credentials as in Step 2d. 
Username: demouser Password: Demouser1!

f. Click "Edit an Existing Client."
ehr_edit

g. Click "Launch App" under the Inferno client. 
ehr_launch

h. Launching the app from the SITE website should then redirect back to Inferno. Click "Continue" again on the pop up to allow redirection to an external website. 

i. Click "Allow" and click on any patient name, the same as Steps 2e-f. 

j. After the tests have completed running, click on "Data Access" to continue. 
ehr_complete

## Step 4: Data Access

a. Click "Start."
data_home

b. Click "Execute."
data_pop

c. Testing is complete! No worries if some of the tests don't pass. 
data_complete

