## Jamf manifests

Jamf manifests solve three problems with managing Configuration Profiles in Jamf Pro:

* Terminal work not required. Admins no longer need to know how to create plists for manageable apps, convert the plists to plain text and upload to Jamf Pro.
* Admins no longer need to maintain their plists outside of Jamf Pro in order to update them.
* All settings are manageable from within Jamf Pro.

### How to use a Jamf manifest

1. After locating a Jamf manifest (you'll find several community-provided manifests [here](https://github.com/Jamf-Custom-Profile-Schemas/)), copy the entire contents of the manifest to your clipboard.  

    ![](images/copy-manifest2.png)
  
2. Log in to Jamf Pro and choose Computers > Configuration Profiles and click the New button to create a configuration profile. Name the profile in the General payload and assign a site, category and distribution method as needed. Set the profile to install at Computer Level.

    ![](images/general-payload.png)

3. Scroll down the list of payloads to Application & Custom Settings. Click the Configure button.

4. Choose the Configure Settings radio button.  
  Set Source to "Custom Schema"  
  Provide the Preference Domain (the manifest may provide this information for you)

    ![](images/application-custom-settings.png)
  
5. Under the Application Properties section, paste the copied manifest under the Schema tab.

    ![](images/pasted-manifest.png)
  
6. Click the Properties tab to view the available manageable settings.

    ![](images/manageable-settings.png)
  
7. Configured each setting as needed. Click the Add/Remove Keys button to disable unwanted settings.

8. Click the *</>* button in the upper right corner of the list to view the resulting plist file.

    ![](images/plist.png)

9. Scope and click Save to deploy the configuration profile.