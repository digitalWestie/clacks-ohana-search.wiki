### Flagging issues with a service

When viewing a service a visitor may flag an issue if they feel the information is inaccurate or out of date. To do this they should fill in the form under the title "Flag an issue", including an email address, reason, and description of the problem. 

Once the form is submitted they will be emailed to confirm their address and the details of the issue. Once they have clicked on the confirm link in the email the administrators of that particular service will be forwarded the details of the issue. In addition to the administrators of the email (as defined in the ohana-admin), the site administrator of the application will be emailed too. The site administrator's email is defiend in the application's config file `application.yml` with the variable `SITE_ADMIN_EMAIL`. 

Any visitors to a service with a confirmed issue will see the reason given but not the description. 

### Clearing issues

To clear an issue, the service's admins must go into the ohana-admin and update the service. Once this is done the issue notification will be removed from the service page.