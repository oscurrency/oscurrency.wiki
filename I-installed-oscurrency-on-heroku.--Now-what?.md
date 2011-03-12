After a successful Heroku install, you should enable some addons.  First, enable the free daily cron add-on:

`heroku addons:add cron:daily`

This will give you extra help shutting down unused [background workers](http://docs.heroku.com/delayed-job).  Workers are used in oscurrency to send email to many recipients.  System broadcast email newsletters created by admins and forum posts created by anyone can trigger a worker to start sending emails to subscribers.  Usually, the worker will be shut down shortly afterwards but sometimes this doesn't happen and the daily cron can act as a safety net so you aren't charged for an idle worker.  It seems midnight is a good time to enable the cron unless you have high usage 24 hours a day.  In that case, it might be worth paying the $3/month for the hourly cron.  You can see when cron was last run and next scheduled with:

`heroku info`

Next, you should log in with the default admin account (see README) and click on the "Admin View" link in the upper right.  This will take you to the Global Preferences page.  Click on the "Edit" link at the bottom.  In the "Edit" form, add your email address to the "Exception Notify Emails" field and click the "Update" button.  If your email is configured correctly, you will now receive email notifications when the code cannot recover from an exceptional condition.

Click "Standard" view and try to make a forum post.  If you do not have a valid credit card on file with Heroku and/or do not have the delayed job add-on enabled, the post will fail and you should receive an exception email with the subject _posts#create (RestClient::PaymentRequired) "402 Payment Required"_ 

`heroku addons:add dj`
 
and try again and you should receive an email copy of your forum post!

Second, enable the free memcache add-on:

`heroku addons:add memcache`

This will improve the response times of the web pages that use memcache.

Most of the preferences in the site web admin interface are self-explanatory.  One that is not obvious:

`Google Calendar src:`

It's called Google calendar because that's its original and common use, but this can be any URL of content that you want displayed on the right hand side to people who are not logged into the site.  To show the url format that displays a google calendar, here is the URL the Austin Time Exchange uses:

> http://www.google.com/calendar/embed?title=&amp;showTitle=0&amp;showTabs=0&amp;height=320&amp;wkst=1&amp;
> bgcolor=%23ffffff&amp;src=austintimeexchange%40gmail.com&amp;color=%23A32929&amp;ctz=America%2FChicago

If you run into any trouble, don't hesitate to email oscurrency@gmail.com, post a question on the [oscurrency google group](https://groups.google.com/forum/#!forum/opensourcecurrency) or in the #oscurrency irc channel on freenode.  That's the way content is usually added to this document.