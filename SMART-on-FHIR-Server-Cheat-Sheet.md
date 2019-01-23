[EHR FHIR Support](https://docs.smarthealthit.org/fhir-support/)

# SMART-on-FHIR

## Allscripts
Registration optional (required for authorization) | OAuth Support | Public and Confidential Clients

### Signing Up
[Developer Signup Documentation](https://developer.allscripts.com/content/fhir/content/Developer_Signup/index.html)

### Sandboxes Available
* DSTU2
    - Professional 17.1
        + Endpoint: https://pro171.open.allscripts.com/FHIR
    - Sunrise 16.3 CU3
        + Endpoint: https://scm163cu3.open.allscripts.com/FHIR
    - Sunrise Latest DEV
        + Endpoint: https://scmlatestdev.open.allscripts.com/FHIR
    - Sunrise 16.3 DEV
        + Endpoint: https://scm163dev.open.allscripts.com/FHIR
    - Touchworks 17.1
        + Endpoint: https://tw171.open.allscripts.com/FHIR
* STU3
    - Touchworks Latest Dev
        + Endpoint: https://twdev.open.allscripts.com/FHIR



## [SMART Sandbox](http://docs.smarthealthit.org/sandbox/)
No registration required | OAuth support

[Customize Sandbox](https://launch.smarthealthit.org/?auth_error=&fhir_version_1=r2&fhir_version_2=r2&iss=&launch_ehr=1&launch_url=&patient=&prov_skip_auth=1&provider=&pt_skip_auth=1&public_key=&sb=&sde=&sim_ehr=1&token_lifetime=15&user_pt=)

### Highlights
* SMART App Server
    - Standards Supported
        + Supports DSTU2 and STU3
    - Launch Types
        + Provider EHR Launch
        + Provider Standalone Launch
        + Patient Standalone Launch
        + Backend Service
        + CDS Hooks Service
### Sandboxes Available
* Open Server
    - DSTU2: https://r2.smarthealthit.org
    - STU3: https://r3.smarthealthit.org
* Protected
    - DSTU2: https://launch.smarthealthit.org/v/r2/fhir
    - STU3: https://launch.smarthealthit.org/v/r3/fhir
### Provider EHR Launch
1. Select *Provider EHR Launch* as the **Launch Type**
2. Select a patient
3. Provide your SMART-on-FHIR Launch URI in the launch pane
4. Select Launch

### Provider Standalone Launch

### Patient Standalone Launch

## [Cerner](https://code.cerner.com/)
Registration optional (required for authorization) | OAuth Support

### Open Sandbox
* Endpoint: https://fhir-open.sandboxcerner.com/dstu2/0b8a0111-e8e6-4c26-a91c-5069cbc6b1ca/:resource[?:parameters]
* Read-only resources

### Secure Sandbox

* Available with [registration](https://code.cerner.com/developer/smart-on-fhir/)
* readable and writable resources

* Provider Endpoint: https://fhir-ehr.sandboxcerner.com/dstu2/0b8a0111-e8e6-4c26-a91c-5069cbc6b1ca/:resource[?:parameters]
* Patient: https://fhir-myrecord.sandboxcerner.com/dstu2/0b8a0111-e8e6-4c26-a91c-5069cbc6b1ca/:resource[?:parameters]

### Creating an Account
![Cerner Account Creation Page](images/cheatsheet/cerner_create_account.png)

### Registering an App

![Cerner Homepage Image](images/cheatsheet/cerner_add_app.png)
![Cerner Register](images/cheatsheet/cerner_register_app.png)
![Cerner Patient Scope](images/cheatsheet/cerner_scope.png)

## [Epic](https://open.epic.com/)
Registration Optional (required for authorization) | OAuth Support

* Sandbox web services are unsecured
* Can register for ID and secret to call secured services

### Endpoints

* Open Endpoint: https://open-ic.epic.com/FHIR/api/FHIR/DSTU2/

You can also [test out their FHIR API in the browser](https://open.epic.com/Clinical/FHIR?whereTo=patient).

* Provides a List of [Open and Production Endpoints](https://open.epic.com/MyApps/Endpoints)

### Creating an Account
Users can log in via OpenID from a number of account providers including Google, Yahoo, AOL.  A credit card is required for identity verification.
![Epic Credit Card Charge Image](images/cheatsheet/epic_credit_card.png)

### Adding an application
Once logged in a user can create an application by filling out a form
![Epic Add an App Image](images/cheatsheet/epic_add_app.png)
![Epic Add an App Image 2](images/cheatsheet/epic_add_app_questions1.png)
![Epic Add an App Image 3](images/cheatsheet/epic_add_app_question2.png)

Submissions are not instantly activated and must be registered and approved in a multistep process.

## [HSPC](https://sandbox.hspconsortium.org/)
Registration Required | OAuth Support | Dyanmic Registration | Manual Registration

### Creating an account
![HSPC Login URL](images/cheatsheet/hspc_login.png)
### Creating a sandbox
![HSPC Create Sandbox](images/cheatsheet/hspc_create_sandbox.png)
### Sandbox Homepage
![HSPC Sandbox Homepage](images/cheatsheet/hspc_sandbox_homepage.png)

### Notes
* The SMART Sandbox hyperlink is http as the https site does not deliver the static files :(

* client_id and client_secrets are not validated by the server.  Options are present for simulating authentication errors.
* Although the endpoints listed on the site indicate https the 'iss' param given is http and does not match (works if you use http)
* Should we be testing Provider Standalone Launch Sequence?