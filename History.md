* __1.4.13__ Allow Groups with no Permissions, Added name for 'users/create' route
* __1.4.12__ Add username to create user form, Move user events to user repo. Add Username field to User views, Return User object from UserRepo->create() method
* __1.4.11__ Remove redundant email->unique in User migration, Added byEmail() function to User Repo
* __1.4.10__ Allow for login via username, Pass user object to sentinel.user.registered event
* __1.4.9__ Updated for Laravel 4.2.  Also, pass complete user object to event listeners when appropriate. 
* __1.4.8__ Allow for the use of Sentry 2.1.*
* __1.4.7__ Bug Fix
* __1.4.6__ Added Custom User Field check to RegisterForm Handler, Fixed 'inGroup' filter bug
* __1.4.5__ Added Custom User Fields and custom permissions, Admins can now create users, Created an option for automatic activation,
* __1.4.4__ Added BG & NB Language files. 
* __1.4.3__ Bug fixes.  Add reflection to SentinelServiceProvider.php.
* __1.4.2__ Added new config options: Default User groups and Post Login redirect location.
* __1.4.1__ Bug fixes.
* __1.4__  Added Event triggers to allow users to set up custom functionality. 
* __1.3.1__ Moved Custom Validation messages into Language file. 
* __1.3__ Added configuration option to turn Registration on or off. 
* __1.2.1__ Added Redirect::guest()
* __1.2__ Added config option for default views, fixed filter namespacing, added Italian language files. 
* __1.1__ Added Config options. Moved named routes into 'Sentinel' namespace.
* __1.0__ Initial version.  A direct port of [L4withSentry](https://github.com/rydurham/L4withSentry) into package form. 