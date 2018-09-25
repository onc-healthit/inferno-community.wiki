* [Step 1: Build a SMART-on-FHIR Sandbox](https://github.com/siteadmin/inferno/wiki/Quick-Start-Guide#step-1-build-a-smart-on-fhir-sandbox)
* [Step 2: Open Inferno](https://github.com/siteadmin/inferno/wiki/Quick-Start-Guide#step-2-open-inferno)
* [Step 3: Get the Conformance Statement](https://github.com/siteadmin/inferno/wiki/Quick-Start-Guide#step-3-get-the-conformance-statement)
* [Step 4: Register Inferno with the OAuth 2.0 Server](https://github.com/siteadmin/inferno/wiki/Quick-Start-Guide#step-4-register-inferno-with-the-sandbox-fhir-server)
* [Step 5: Launch the Inferno App](https://github.com/siteadmin/inferno/wiki/Quick-Start-Guide#step-5-launch-the-inferno-app)
* [Step 6: Test Argonaut Profile Conformance](https://github.com/siteadmin/inferno/wiki/Quick-Start-Guide#step-6-test-argonaut-profile-conformance)

Inferno, a project for The Office of the National Coordinator for Health Information Technology, is a tool designed to test and certify health IT systems for conformance to interoperability standards. The tool is organized into a series of test sequences, each of which perform a set of actions against a FHIR server and related security services. These actions contain tests to ensure that the server is responding to client requests as expected.

# Step 1: Build a SMART-on-FHIR Sandbox

Before you begin using Inferno, you need a FHIR server to test.  Many vendors (including, Epic, Cerner, AllScripts, etc.) have released public-facing FHIR server sandboxes that developers can use to test out FHIR applications.  For the purposes of this guide, you will be using a sandbox provided by the [Health Services Platform Consortium (HSPC)](https://www.hspconsortium.org/).

<!-- TODO: More screenshots for this step -->

* Go to https://sandbox.hspconsortium.org/#/start and click the 'Sign Up' button on the welcome page
* Follow the instructions to create an HSPC account
* Create a new DSTU 2 Sandbox
* Locate the SMART DSTU2 FHIR endpoint found under Settings

![Sandbox](images/sandbox.png)

# Step 2: Open Inferno

Now that you have a sandbox FHIR server set up, you can start using Inferno:

* Go to http://inferno.healthit.gov/inferno
* Enter the SMART DSTU2 FHIR endpoint into the prompt and click 'Begin'

![Inferno Splash](images/inferno_splash.png)

Inferno is organized into a series of test sequences, each which perform a set of actions against a FHIR server and related security services. These actions contain tests to ensure that the FHIR server is responding to client requests as expected.

# Step 3: Get the Conformance Statement
The first step of any FHIR server testing is discovering the capabilities of the FHIR server.  The [Conformance Statement](https://www.hl7.org/fhir/DSTU2/conformance.html) includes technical details about the FHIR server, including its OAuth endpoints and support for various FHIR resources.

* Click the 'Run' button for the 'Conformance Statement' sequence

![Conformance](images/conformance.png)

* Inferno will run a series of tests related to the Conformance Statement and return test results

![Conformance Results](images/conformance_results.png)

* Inferno includes many details about each test, the HTTP(S) requests and responses, and reasons why the tests may have failed.  To see these details, click on any of the tests:

![Conformance Results Detail](images/conformance_results_detail.png)

# Step 4: Register Inferno with the Sandbox FHIR Server

Before the Inferno client can launch a SMART-on-FHIR application that retrieves data from the FHIR server, it needs to be registered with the FHIR server.  This can be done manually or through the [OAuth 2.0 Dynamic Client Registration Protocol](https://tools.ietf.org/html/rfc7591). For this quick start guide, use the Dynamic Registration sequence:

* Click the 'Run' button for the 'Dynamic Registration' sequence
* When asked for the test parameters, leave the default values alone and click 'Execute'

![Dynamic Registration](images/dynamic_registration.png)

* This sequence will return a `client ID` for the Inferno client, to be used in the next step

# Step 5: Launch the Inferno App

*Note: Once you have run the dynamic registration sequence, you may run either the Standalone Launch Sequence or the EHR Launch Sequence.*

This quick-start guide will focus on the [Standalone Launch Sequence](http://www.hl7.org/fhir/smart-app-launch/#standalone-launch-sequence):

* Click the 'Run' button for the 'Standalone Launch' sequence
* Click 'Execute' to launch the sequence

![Standalone Launch](images/standalone_launch.png)

* The Standalone Launch Sequence will redirect you to a patient picker. Select a patient by clicking on a patient name

![Patient Picker](images/patient_picker.png)

* Click 'Authorize' to authorize Inferno

![Authorize](images/authorize.png)

* This sequence will provide Inferno with a `patient ID` (which will limit the profile conformance tests to a single patient) and a `bearer token` (which serves as the authorization mechanism for future requests to the FHIR server)

# Step 6: Test Argonaut Profile Conformance

Now that the Inferno app has been launched, you can use the `patient ID` and `bearer token` to query patient data from the FHIR server.  The responses to these queries will be used to judge how conformant the FHIR server is to the profiles in the [Argonaut Data Query Implementation Guide](http://www.fhir.org/guides/argonaut/r2).

* Click the 'Run' button for the 'Patient' sequence (the first of the Argonaut Profile Conformance sequences)
* Among other things, Inferno will check the `Patient` data that the FHIR server returns against the [Argonaut Patient Profile](http://www.fhir.org/guides/argonaut/r2/StructureDefinition-argo-patient.html) and return test results