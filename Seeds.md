### Database Seeds
The seeds provided by the repo will create two groups and two user accounts.

__Groups__
* Users
* Admins

__Users__
* user@user.com  *Password: sentryuser*
* admin@admin.com *Password: sentryadmin*

To run the Migrations:
```bash
php artisan migrate --package=rydurham/sentinel
```

To seed the Database: 
```bash
php artisan db:seed --class="SentinelDatabaseSeeder"
```