_Pathfinder_ can send E-mails by certain user actions. If you want to use this feature, you have configure _Pathfinder_ to use an existing mail server.

Actions that send E-mails:

- When a user sets up a _rally point_ there is an optional "poke" option available that can be used to send a mail.
  - This can be used in a _[Slack](https://slack.com/)_ or _[Discord](https://discordapp.com/)_ chat to _pipe_ mails to it by using an E-mail bot.
- When a user deletes its account, a confirmatio nmail is send to that user.

***

#### How to setup _SMTP_ configuration [optional]

- Add your _SMTP_ setting to the `SMTP-` section in your [environment.ini](https://github.com/exodus4d/pathfinder/blob/master/app/environment.ini)
  - Hint: Add quotes around your password if it contains any special characters like `,`.
- Add a recipient mail address for _rally point_ poke notifications. Add a valid mail address to `[PATHFINDER.NOTIFICATION]` section.