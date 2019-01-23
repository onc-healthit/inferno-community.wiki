No registration is required.  It does not support OAuth, but it can simulate authentication errors.

A [SMART App Launcher](https://launch.smarthealthit.org/?auth_error=&fhir_version_1=r2&fhir_version_2=r2&iss=&launch_ehr=1&launch_url=&patient=&prov_skip_auth=1&provider=&pt_skip_auth=0&pt_skip_login=0&public_key=&sb=&sde=&sim_ehr=1&token_lifetime=15&user_pt=https%3A%2F%2Flaunch.smarthealthit.org%2Fv%2Fr2%2Fsim%2FeyJrIjoiMSJ9%2Ffhir) is provided which allows users to configure an endpoint.

The launch types provided include:
  * Provider EHR Launch
  * Provider Standalone Launch
  * Patient Standalone Launch
  * Backend Service
  * CDS Hooks Service

## Patient Standalone Launch Example
[The configuration is here](https://launch.smarthealthit.org/?auth_error=&fhir_version_1=r2&fhir_version_2=r2&iss=&launch_pt=1&launch_url=&patient=&prov_skip_auth=1&provider=&pt_skip_auth=0&pt_skip_login=0&public_key=&sb=&sde=&token_lifetime=15&user_pt=https%3A%2F%2Flaunch.smarthealthit.org%2Fv%2Fr2%2Fsim%2FeyJrIjoiMSJ9%2Ffhir)

The FHIR Server URL that should be used with Inferno is: **https://launch.smarthealthit.org/v/r2/sim/eyJrIjoiMSIsImIiOiJodHRwczovL2xhdW5jaC5zbWFydGhlYWx0aGl0Lm9yZy92L3IyL3NpbS9leUpySWpvaU1TSjkvZmhpciJ9/fhir**

Any clientid can be provided (just make one up)