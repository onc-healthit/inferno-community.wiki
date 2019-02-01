Cerner Provides both open (no registration required) and secure (registration required) sandboxes.

## Open Sandbox
FHIR Server URL: **https://fhir-open.sandboxcerner.com/dstu2/0b8a0111-e8e6-4c26-a91c-5069cbc6b1ca**

FHIR Standalone Server URL: **https://fhir-myrecord.sandboxcerner.com/dstu2/0b8a0111-e8e6-4c26-a91c-5069cbc6b1ca**

See the [Cerner Documentation](https://fhir.cerner.com/millennium/dstu2/) for more details.

## [Secure Sandbox](https://code.cerner.com/developer/smart-on-fhir/apps)

### Creating an Account
Create an account at **https://cernercare.com/accounts/create**

### Registering an App for Standalone
Access the [secure sandbox](https://code.cerner.com/developer/smart-on-fhir/apps) using the account you created above.
Click "New App"
![Cerner Homepage Image](images/cheatsheet/cerner_add_app.png)

Add an app name. Set the App Type to "Patient".
 
Under the "User Scopes" section, select all the patient scopes you want the app to be able to access. 

Click Register

### Using Standalone with Inferno
Clicking the app you just created will show you the client-id you can use with Inferno.

Launch inferno using https://fhir-myrecord.sandboxcerner.com/dstu2/0b8a0111-e8e6-4c26-a91c-5069cbc6b1ca

Cerner does not allow use of wildcards(\*). So instead of patient/\*.read you will need to specify a particular scope of resource you will be using. 
Something like "patient/Patient.read patient/Observation.read patient/AllergyIntolerance.read" etc. 
For the list of resources, visit http://fhir.cerner.com/.

[List of patients and logins](https://docs.google.com/document/d/1yQXPHs5cqFuoBg6A1SW0495lUpNHb5cPoRlX28TRcck/edit)

### Useful Links
[Forum for Cerner Fhir Developers](https://groups.google.com/forum/#!forum/cerner-fhir-developers)
[Smart on Fhir tutorial](https://engineering.cerner.com/smart-on-fhir-tutorial/#introduction)
