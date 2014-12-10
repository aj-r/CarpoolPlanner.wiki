CarpoolPlanner uses a MySQL database, so you need to install MySQL if you haven't already.

Then, run each of the scripts in the CarpoolPlanner/SQL folder in order. This will automatically create a CarpoolPlanner user called 'admin' with password 'admin'.

The application currently assumes that your MySQL root user has no password. If this is not the case, then you need to edit the LocalMySql connection string in CarpoolPlanner/Web.Debug.config and CarpoolPlanner.NotificationService/App.Debug.config

**Please do NOT commit** changes to Web.Debug.config/App.Debug.config if they only apply to your local setup.