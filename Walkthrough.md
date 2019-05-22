This **Walkthrough** introduces the concept of Inferno and shows you how to use the ONC Inferno Reference Implementation against a publicly available SMART-on-FHIR sandbox.  Inferno is capable of teseting a wide variety of tests, but this guide will demonstrate Inferno testing against the requiremetns of the proposed [ONC certification criteria](https://www.healthit.gov/topic/laws-regulation-and-policy/notice-proposed-rulemaking-improve-interoperability-health), which is basd on FHIR DSTU2.

* [Step 1: Build a SMART-on-FHIR Sandbox](https://github.com/siteadmin/inferno/wiki/Walkthrough#step-1-build-a-smart-on-fhir-sandbox)
* [Step 2: Open Inferno](https://github.com/siteadmin/inferno/wiki/Walkthrough#step-2-open-inferno)
* [Step 3: Get the Conformance Statement](https://github.com/siteadmin/inferno/wiki/Walkthrough#step-3-get-the-conformance-statement)
* [Step 4: Register Inferno with the OAuth 2.0 Server](https://github.com/siteadmin/inferno/wiki/Walkthrough#step-4-register-inferno-with-the-sandbox-fhir-server)
* [Step 5: Launch the Inferno App](https://github.com/siteadmin/inferno/wiki/Walkthrough#step-5-launch-the-inferno-app)
* [Step 6: Test Argonaut Profile Conformance](https://github.com/siteadmin/inferno/wiki/Walkthrough#step-6-test-argonaut-profile-conformance)

# Step 1: Build a SMART-on-FHIR Sandbox

Before you begin using Inferno, you need a FHIR server to test.  Many vendors (including, Epic, Cerner, AllScripts, etc.) have released public-facing FHIR server sandboxes that developers can use to test out FHIR applications.  For the purposes of this guide, you will be using a sandbox provided by the [Health Services Platform Consortium (HSPC)](https://www.hspconsortium.org/).

Details of how each vendor system handles these steps differ slightly, but they generally follow the same general workflow.

<!-- TODO: More screenshots for this step -->

* Go to https://sandbox.hspconsortium.org/#/start and click the 'Sign Up' button on the welcome page
* Follow the instructions to create an HSPC account
* Create a new DSTU 2 Sandbox
* Locate the SMART DSTU2 FHIR Endpoint found under Settings and copy it to a file for later reference

![Sandbox](images/sandbox.png)

Note that we will be alternating between the HSPC Sandbox system and Inferno through the course of this walkthrough.  Demonstration of the requirements of a SMART on FHIR server require a number of user-driven steps, including client registration and app launch, some of which require initiation from within the Sandbox system.


# Step 2: Open Inferno

Now that you have a sandbox FHIR server set up, you can start using Inferno:

* Go to http://inferno.healthit.gov/inferno
* Select 'Try It Here' ONC Program Edition', which is an instance of Inferno configured to specifically test the requirements of the criteria in the ONC proposed rule.

![Inferno Splash](images/inferno_landing.png)

# Step 3: Select FHIR Version and Enter FHIR Endpoint

The ONC proposed rule currently specifies DSTU2 as the required version of FHIR.  However, Inferno provides a reference set of tests for FHIR R4 in the case that the final rule requires FHIR R4.  This walkthrough will demonstrate the DSTU2 set of tests.

* Select "Proposed ONC Health IT Certification Tests (FHIR DSTU2)"
* Enter the FHIR URI that was retrieved from the HSPC Sandbox site in Step 1
* Click 'Begin'

![Inferno Version Choice](images/inferno_version_choice.png)

# Step 4: Perform Discovery and Registration Tests

Inferno's tests for the proposed ONC certification critiera are organized into four steps.  This allows the tester to walk through the requirements in an order similar to what would be done in a real world situation, while limitting redundant testing.

The first step verifies that the system is capable of performing manual client registration and supports capability discovery using service metadata provided by the FHIR and SMART on FHIR specifications. 

![Inferno First Step](images/inferno_first_step.png)

* Click Start.  You will presented with a modal that provides necessary registration information for Inferno for use in HSPC, and accepts a 'Client ID' field.

![Inferno Discovery Modal](images/discover_modal.png)

* Note the 'Launch URI' and 'Redirect URI' fields
* In a separate window, manually register Inferno as an app in your HSPC Sandbox by clicking on the '+' icon in the 'Apps' section of the sandbox.  Enter in the 'Launch URI' and 'Redirect URI' and give the app a reasonable name (e.g. Inferno).  You may leave the scopes empty, as it will prefill with a default set of scopes.  You can choose either a Confidential or Public Client, for the purpose of this demo choose Public.
* At the time of the writing of this guide, HSPC did not fully support the scope requirements of the SMART App Launch Guide, and therefore fails if default scopes are used.  For the purposes of this walkthrough, set the scope to  `launch/patient openid profile offline_access launch patient/*.* user/*.*`  

![HSPC Manual Registration](images/manual_registration.png)

* You will be given a 'Client ID', copy this and in the Inferno browser window and click 'Execute'.
* The tests will execute, and an overall test result for the entire step will be presented, along with results for each component of the test.  Click on 'details' for more information about any component of the test.

![Discovery Complete](images/discovery_complete.png)

* Inferno provides in-depth information about what occured during the course of the test to help debug any possible errors.  This includes pass/fail status on any given test, a list of errors, HTTP requests made during the course of the test, and a detailed test description.


![Discovery Complete](images/result_details.png)

# Step 5: Perform Standalone Patient App Tests

After you have finished reviewing the results from the Discovery and Registration tests, click on the 'Standalone Patient App' tab to progress to the next step in the test procedure. This test demonstrates that a server is capable of handling a standalone launch from a patient-centric applciation; e.g. a mobile device.  

* Click on the start button to begin.

![Standalone Screenshot](images/standalone_screenshot.png)

* The HSPC Sandbox does not fully support the requirements of the SMART App Launch guide, and therefore rejects the prefilled set of scopes required by default.  Enter in the following scopes instead: `launch/patient user/*.* openid profile offline_access`.

![Standalone Modal](images/standalone_modal.png)

*  Once you click 'Execute', Inferno will notify you that it is redirecting you to the HSPC Authorization server as part of the SMART on FHIR / OAuth launch sequence.
* Follow the instructions on the screen, including selecting a patient to authorize, and which services to authorize.

![Standalone Redirect](images/redirect.png)
![Standalone Authorize](images/authorize.png)
![Standalone Error](images/standalone_error.png)

# Step 6: Perform EHR Launch App Tests

Continue on to the 'EHR Launch' set of tests.

![EHR Prerun](images/inferno_ehr_prerun.png)

* The HSPC Sandbox does not fully support the requirements of the SMART App Launch guide, and therefore rejects the prefilled set of scopes required by default.  Enter in the following scopes instead: `launch/patient user/*.* openid profile offline_access`.

![EHR Modal](images/ehr_modal.png)

![EHR Waiting](images/ehr_launch_redirect.png)
![EHR Waiting](images/hspc_launch.png)
![EHR Picker](images/ehr_picker.png)
![EHR Launch Rediect](images/ehr_launch_redirect.png)


# Step 7: Perform Data Access Tests
![Data Access](images/inferno_data_access.png)
![Data Access Modal](images/data_access_modal.png)

# Step 8: Review Results

![Report](images/report.png)