The 'example-name-1234' string that heroku generates is used by the installation script in three places.

**1. Domain Name**

Changing the domain name can be done through the heroku dashboard. just change the "name" field at https://dashboard.heroku.com/apps/example-name-1234/settings and the new domain will resolve correctly.

also replace the example-name-1234 in SERVER_NAME under /admin/preferences/1/edit so that links in system emails use the new domain name. keep the .herokuapp.com suffix unless you are using a custom fully qualified domain name.

**2. Site Title**

The site title (or app name) is displayed to visitors as the header of the main landing page, for instance.

to change site title, change APP_NAME under /admin/preference/1/edit

3. [[Default Group Name]]