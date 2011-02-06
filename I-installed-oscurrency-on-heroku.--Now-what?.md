After a successful Heroku install, you should enable the free daily cron add-on:

`heroku addons:add cron:daily`

This will give you extra help shutting down unused [background workers](http://docs.heroku.com/delayed-job).  Workers are used in oscurrency to send email to many recipients.  System broadcast email newsletters created by admins and forum posts created by anyone can trigger a worker to start sending emails to subscribers.  Usually, the worker will be shut down shortly afterwards but sometimes this doesn't happen and the daily cron can act as a safety net so you aren't charged for an idle worker.  It seems midnight is a good time to enable the cron unless you have high usage 24 hours a day.  In that case, it might be worth paying the $3/month for the hourly cron.  You can see when cron was last run and next scheduled with:

`heroku info`
