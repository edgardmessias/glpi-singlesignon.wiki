You can configure the following options when creating or editing a SSO provider:

* **Single Sign-On Provider**
  * **Scope**: Used to delimit the level of privilege the plugin will have from user information (e.g. in Office 365, it typically uses "User.Read" to get the name, work location and e - user mail, but additional information from the provider may require a more privileged scope). The scope name varies depending on the provider. 
  * **Extra Options**: Allows you to add additional parameters to **Authorization URL** (there are some configuration tips in the tooltip available next to the field).
  * **Use Email as Login**: Allows you to define whether your users can log in to GLPI only using their email address. If set to "No", the plugin will attempt to check whether the SSO provider fields ['userPrincipalName', 'login', 'username', 'id', 'name', 'displayName'] to match a GLPI user account.
  * **AuthorizedDomains**: Provide a list of domains allowed to log in through this provider (separated by commas, no spaces). Example: ``example.com``. Since version 1.4.1, the plug-in also uses this information to auto-sellect the provider user account for login when user is authenticated in multiple accounts through the same provider through ``domain_hint`` URL parameter when only a unique domain is set up on this field.
  * **Split Name**: Allows you to log in to GLPI using the user login in the format "``username``" instead of "``username@domain.local``" to do a user account check against the GLPI user database.
