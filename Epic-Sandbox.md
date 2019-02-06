## [Epic](https://open.epic.com/)
Registration Optional (required for authorization) | OAuth Support

* Sandbox web services are unsecured
* Can register for ID and secret to call secured services

### Endpoints

* Open Endpoint: https://open-ic.epic.com/argonaut/api/FHIR/Argonaut/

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

### Launching using Standalone
Use the nonprod client id specified from the app you created. 

Use user: fhirjason pw: epicepic1 to log into the mychart page and select Jason Argonaut

### Launching with EHR Launch

Navigate to the [Epic Launchpad](https://open.epic.com/Launchpad/OAuth2Sso) to select your patient 

Click "Launch App" after you started the EHR launch sequence

Sample patients and patient id's:
* Jason Argonaut : Tbt3KuCY0B5PSrJvCu2j-PlK.aiHsu2xUjUM8bWpetXoB
* James Kirk : ToHDIzZiIn5MNomO309q0f7TCmnOq6fbqOAWQHA1FRjkB
* Emily Williams : TwncfOQytqCYtmJKvdpDOSU7U1upj6s9crg-PFHQgSO0B


