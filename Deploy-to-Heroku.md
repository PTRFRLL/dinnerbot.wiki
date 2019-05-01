Heroku offers free hosting for small apps. Perfect for DinnerBot.

_This assumes you already have a Heroku account and the Heroku CLI already installed on your machine_

1. Login to Heroku and create a new app.

2. Clone this repo, edit `config.js` to contain your bot token and discord channel id ([detailed here](https://github.com/PTRFRLL/dinnerbot#getting-started))

3. In the root of the project, create a file named `Procfile` and add this to it `worker: node app.js`

4. Follow the instructions on Heroku under `Deploy using Heroku Git` to deploy the app.

5. On the Heroku dashboard, under Resources, switch off `web` and turn on `worker`
![Heroku Deploy](https://i.imgur.com/daeSiPv.png)

6. Verify DinnerBot is running by checking the Heroku logs, you should see lines like so:

```
app[worker.1]: 2019-05-01 20:26:04: Connected to [SERVER]
app[worker.1]: 2019-05-01 20:26:04: Listening on #[CHANNEL NAME]
app[worker.1]: 2019-05-01 20:26:04: DB synced
```