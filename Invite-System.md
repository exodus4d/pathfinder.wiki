If you want to limit the number of new Accounts and/or prevent "unknown" users on your installation (e.g. for beta testing,...), you should configure/activate the *Invite System*. Any new account registration requires a valid, unique `registration key`.

> Make sure, your *SMTP* Server is working correct. Registration Keys are send automatically

- Fill up the table `registration_key` with unique keys and leave all other colums empty (e.g. few hundred rows) (use *MySQL* **Hash Funktions** for this! Don´t add them manually! :)
- Set `Invite` Flag to **1** in pathfinder.ini This activates the *Invite System*.
- Set `INVITE_LIMIT` to the maximum number of Keys that should be handed out (e.g. 100)
- Visit `[YOUR_INSTALLATION]?register` URL. That should pop up a dialog.
- Enter your valid Email, and you should receive your personal key.
- The key must match the Email entered during the registration process

> If you dont use this feature. Just disable `Invite` flag (set `0`) and no *Registration Key* field is shown during the Registration Process.
