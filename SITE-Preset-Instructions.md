These instructions describe how to use Inferno with the FHIR Sandbox provided by SITE. 

* [Step 1: Discovery & Registration](#step-1-discovery-&-registration)
* [Step 2: Standalone Patient App](#step-2-standalone-patient-app)
* [Step 3: EHR Practitioner App](#step-3-ehr-practitioner-app)
* [Step 4: Data Access](#step-4-data-access)
* [Troubleshooting](#troubleshooting)

To get started, go to [Inferno](https://inferno.healthit.gov/inferno/), scroll to the bottom of the page and select "SITE FHIR Sandbox" from the preset vendor configurations. Click "Begin."
[[images/preset_images/index_page.png]]

## Step 1: Discovery & Registration

a. Click "Start" on the Discovery and Registration page. 
[[images/preset_images/dr_home.png]]

b. In the pop-up, notice that the "Client ID" and "Client Secret" fields have already been filled in. Click "Execute."
[[images/preset_images/dr_pop.png]]

c. After the tests have completed running, you may click on the "Show Details" button for any of the tests to see more information about them. When you are ready to continue, click on "Standalone Patient App" at the top of the page. 
[[images/preset_images/dr_complete.png]]

## Step 2: Standalone Patient App

a. Click "Start" on the Standalone Patient App page.
[[images/preset_images/spa_home.png]]

b. In the pop-up, all of the fields should already be filled in. Scroll to the bottom of the pop-up and click "Execute."
[[images/preset_images/spa_pop.png]]

c. Inferno will ask for your permission to be redirected to an external website. Click "Continue."
[[images/preset_images/spa_ext.png]]

d. Inferno will redirect you to the login page for the SITE FHIR Server. Use the demo username and password to log in. _Username: demouser Password: Demouser1!_

<img src="images/preset_images/spa_login.png" width="450">

e. Click "Allow" to let Inferno have access to the requested scopes. 

<img src="images/preset_images/spa_allow.png" width="450">

f. Click on any patient name to select them for the test. 
[[images/preset_images/spa_patient.png]]

g. After the tests have completed running, click on "EHR Practitioner App" to continue. 
[[images/preset_images/spa_complete.png]]

## Step 3: EHR Practitioner App

a. Click "Start" on the EHR Practitioner App page. 
[[images/preset_images/ehr_home.png]]

b. Scroll to the bottom of the pop-up and click "Execute."
[[images/preset_images/ehr_pop.png]]

c. The pop-up "Waiting at LAUNCH URI" should appear. In a separate tab, go to the 
[SITE FHIR Server Website](https://fhir.sitenv.org/secure/).

[[images/preset_images/ehr_wait.png]]

d. Ensure that the FHIR Server is on version DSTU2, and click on "Login."
[[images/preset_images/ehr_login.png]]

e. Log in with the same credentials as in Step 2d. _Username: demouser Password: Demouser1!_

<img src="images/preset_images/spa_login.png" width="450">

f. Click "Edit an Existing Client."

<img src="images/preset_images/ehr_edit.png" width="450">

g. Click "Launch App" under the Inferno client. 
[[images/preset_images/ehr_launch.png]]

h. Launching the app from the SITE website should then redirect back to Inferno. Click "Continue" again on the pop-up to allow redirection to an external website. 
[[images/preset_images/spa_ext.png]]

i. Click "Allow" and click on any patient name, the same as Steps 2e-f. 

<img src="images/preset_images/spa_allow.png" width="450">
[[images/preset_images/spa_patient.png]]

j. After the tests have completed running, click on "Data Access" to continue. 
[[images/preset_images/ehr_complete.png]]

## Step 4: Data Access

a. Click "Start" on the Data Access page. 
[[images/preset_images/data_home.png]]

b. In the pop-up, click "Execute."
[[images/preset_images/data_pop.png]]

c. Testing is complete! No worries if some of the tests don't pass.

## Troubleshooting

Check that SITE FHIR server information is correct: 
* Go to [SITE FHIR Server Website](https://fhir.sitenv.org/secure/).
* Log in on the DSTU2 FHIR server (_Username: demouser Password: Demouser1!_)
* Click "Edit Existing Client"
* Click "Edit" on the "Inferno" client
* If there is no "Inferno" client, then go back to the previous page, click "Register a New Client."
* Ensure that the information in the pop-up is the same as below. 
  * Contact Name: Robert Scanlon
  * Contact Email: rscanlon@mitre.org
  * Organization Name: MITRE
  * Client Name: Inferno
  * Redirect URL: https://inferno.healthit.gov/inferno/oauth2/static/redirect
  * Launch URL: https://inferno.healthit.gov/inferno/oauth2/static/launch

<img src="images/preset_images/edit_client.png" width="450">