August 23rd Meeting Summary 

Skype

The following issues were discussed:

* what needs to be done before we merge rails31 branch into master.
Discussed calling this the promotion instead of the merge
* Removing insoshi features
wall, blog, events code to be deleted
forum to be optional
* enable multiple banks (independent admin) in the same instance
there is already the ability to have  admins for each group/currency
 http://www.opensourcecurrency.org/p/new-features-video.html
* UX upgrades
proposal of using bootstrap, it has a lot of UX study behind it
 if we keep the ajax interaction, use some actual js framework like angular or ember
* Issues for the promotion:
some optimization: there are some horrendous loops which call N^2 times the database that NEED to be corrected.
* switch to some actual js framework for the UI,  (angular, ember, anyone does)
remove the rails views, serve only json
 the current javascript ui is not very maintainable and saverio is proposing using one of the new javascript frameworks that will make the UX easier to modify
 js framework (once we decide which) has much higher gains (simpler code, lighter application, much quicker) but it's more difficult to do, and can't be done without a javascript expert
the main advantage of using a JS framework is that all UI is built by the browser, so we offload a lot of work from the server. the server only ever serves JSON data (in a perfect world) and the client reads it and builds the correct HTML pieces
* PLAN:
1. before promotion
cleanup of blog, wall and events code
optional forum (admin)
code modernization
2. after promotion
UI/UX (possibly bootstrap)
start experimenting or working on "local app" (that is, using more and more JSON instead of precooked HTML from the server)
* when inserting girl_friday, I just took the existing delayed things and converted them to GF queues
"create specific queues for mailers, and use them instead of the existing ones, so most of the logic is run before enqueuing"
the reason it wasn't done that way with DJ was because of cost concerns
but there are no cost concerns with GF
