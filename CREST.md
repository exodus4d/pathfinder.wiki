*Pathfinder* requires *CCP´s CREST* API to work. *CREST* handles all the login/authentication process for each user. 

There is no user specific data (e.g. hashed passwords,...) stored in the DB anymore (like in previous releases). This is much more secure, than doing all the login stuff in *Pathfinder* itself. Therefore you have to register your installation on *CCP*s developer page. 

**Registration URL: https://developers.eveonline.com/applications**

***

#### 1. Register installation

1. Go to "**MANAGE APPLICATIONS**" -> "**CREATE NEW APPLICATION**"
- Choose a **name** of your choice for your installation (e.g. "Pathfinder")
- Enter a **description** for this installation
- Change "**CONNECTION TYPE**" to "**CREST Access**" (this will grant you access to all *CREST* API endpoints)
- Add new "**PERMISSIONS**" (`scopes`) for your app:
 - Add "**characterLocationRead**" (required for character tracking)
 - Add "**characterNavigationWrite**" (required for waypoint actions)
- Set your "**CALLBACK URL**"
 - Set `https://[YOUR_DOMAIN]/sso/callbackAuthorization`. This is the redirect URL for any *SSO* login.
- Click "**CREATE APPLICATION**"

###### When you are done, it should look like this:

![](http://i.imgur.com/T3a5xD2.png)

***

#### 2. Set `CLIENT_ID` and `SECRET_KEY`

You should now receive a `CLIENT_ID` and `SECRET_KEY` from that page. Both keys are unique and are required by *Pathfinder*. The `CLIENT_ID` is used to to identify your installation and is used in each *CREST* API request. The `SECRET_KEY` is private and works as a validation token (**keep this key private!**)

- Add both keys to your `environment.ini` config file.

***

#### 3. You are done! - Check if your login works

***

#### Additional Information [optional]

- With the default configuration, the `DEVELOP` environment section uses *SISI-CREST* (test-server). This means, any in-game action (e.g. character tracking, set waypoints,...) will happen based on your *SISI*- *EVE-ONLINE* client. This can be changed by editing `CCP_CREST_URL` and `SSO_CCP_URL` in your `environment.ini` file.
- In case *CREST* is down (e.g. daily *EVE* server downtime), you will not able to log in into *Pathfinder* as well.