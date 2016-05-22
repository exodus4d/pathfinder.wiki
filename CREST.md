*Pathfinder* requires *CCP´s CREST* API to work. *CREST* handles all the login/authentication process for each user. 

There is no user specific data (e.g. hashed passwords,...) stored in the DB anymore (like in previous releases). This is much more secure, than doing all the login stuff in *Pathfinder* itself. Therefore you have to register your installation on *CCP*s developer page. 

**Registration URL: https://developers.eveonline.com/applications**

***

#### 1. Register installation

1. Go to "**MANAGE APPLICATIONS**" -> "**CREATE NEW APPLICATION**"
- Choose a **name** of your choice for your installation (e.g. "Pathfinder")
- Enter a **description** for this installation
- Change "**CONNECTION TYPE**" to "**CREST Access**" (this will grant you access to all *CREST* API endpoints)
- Add new "**PERMISSIONS**" for your app:
 - Add "**characterLocationRead**" (required for character tracking)
 - Add "**characterNavigationWrite**" (required for waypoint actions)
- Set your "**CALLBACK URL**"
 - Set `https://[YOUR_DOMAIN]/sso/callbackAuthorization`. This is the redirect URL for any *SSO* login.

