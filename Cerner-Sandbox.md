Cerner Provides both open (no registration required) and secure (registration required) sandboxes.

## Open Sandbox
FHIR EHR-launch Server URL: **https://fhir-ehr.sandboxcerner.com/dstu2/0b8a0111-e8e6-4c26-a91c-5069cbc6b1ca**

FHIR Standalone Server URL: **https://fhir-myrecord.sandboxcerner.com/dstu2/0b8a0111-e8e6-4c26-a91c-5069cbc6b1ca**

See the [Cerner Documentation](https://fhir.cerner.com/millennium/dstu2/) for more details.

## [Secure Sandbox](https://code.cerner.com/developer/smart-on-fhir/apps)

### Creating an Account
Create an account at **https://cernercare.com/accounts/create**

Or [Login Here](https://cernercare.com/accounts/login?returnTo=https%3A%2F%2Fcode.cerner.com%2Fdeveloper%2Fsmart-on-fhir%2Fauth%2Fcernercare%2Fcallback%3Forigin%3Dhttps%253A%252F%252Fcode.cerner.com%252Fdeveloper%252Fsmart-on-fhir%252F%26_method%3Dpost)

### Registering an App
Access the [secure sandbox](https://code.cerner.com/developer/smart-on-fhir/apps) using the account you created above.
Click "New App"
![Cerner Homepage Image](images/cheatsheet/cerner_add_app.png)

Add an app name. 

For a standalone launch, set the App Type to "Patient".
For an EHR launch, set the App Type to "Provider"

Under the "User Scopes" section, select all the patient scopes you want the app to be able to access. 

Click Register

### Using Sandbox with Inferno
Clicking the app you just created will show you the client-id you can use with Inferno.

Launch inferno using one of EHR-launch or Standalone urls.  

Cerner does not allow use of wildcards(\*). So instead of patient/\*.read you will need to specify a particular scope of resource you will be using. 
[EHR-launch scope information](https://engineering.cerner.com/smart-on-fhir-tutorial/#request-authorization)

[List of patients and logins](https://docs.google.com/document/d/1yQXPHs5cqFuoBg6A1SW0495lUpNHb5cPoRlX28TRcck/edit)

### Useful Links
[Forum for Cerner Fhir Developers](https://groups.google.com/forum/#!forum/cerner-fhir-developers)
[Smart on Fhir tutorial](https://engineering.cerner.com/smart-on-fhir-tutorial/#introduction)
