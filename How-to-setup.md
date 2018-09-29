To setup, You need 2 servers.

Create a web hook in those servers - https://letsma.ga/1Xw.gif
(do this for both)

Grab the 'WEBHOOK URL'
Go to src/bot.py
Now edit the code:
``
webhook1 = 'hook1'
webhook2 = 'hook2`
``
to look like:
``
webhook1 = 'https://discordapp.com/api/webhooks/YOUR_WEBHOOK'

webhook2 = 'https://discordapp.com/api/webhooks/YOUR_2ND_WEBHOOK`
``

Now finally, Go to credentials.py and edit
`BOT_TOKEN = 'token`
to look like
`BOT_TOKEN = 'BOT ID'`