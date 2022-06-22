# Setting up your Discord Bot
1. Go to https://discord.com/developers/applications
2. Click on New Application in the top right corner
3. Name it whatever you want (Preferrably FireStarter)
4. Click the copy button under application id and paste it into the config.json file in the clientID object
5. Click the Bot button under the Settings tab
6. Click the Add Bot button
7. Turn off the public bot option under Authorization Flow
8. Turn on all of the options under Privileged Gateway Intents
9. Click on the button that says Reset Token
10. Copy the token and paste it into the config.json file in the token object
11. Click on the OAuth2 Tab on the left side and click in URL Generator
12. In the scopes section, select both bot, and applications.commands
13. Press the copy button next to the url at the bottom of the page and paste it in a new tab
14. Select which server you want to add it to
15. Once the bot is added, right click the server icon and select the Copy ID option
16. Paste the copied id into the GuildID object in the config.json file 

### Next Steps
- [Running the bot](https://github.com/CherryYeti/Firestarter/wiki/Running)