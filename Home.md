# MuseCLI
MuseCLI generates a discord.js bot with music features for you! You can use the `generate` subcommand to automatically generate boilerplate codes for commands and events so you don't have to keep rewriting repeated codes!

## Commands
- Start a new project:\
    `muse (n)ew <project-name> <template> [--git] [--skipInstall] [--packageManager=(NPM/yarn)]`

    Templates currently available: TypeScript
    | Flags            | Default | Options     | What it does                                 |
    | ---              | ---     | ---         | ---                                          |
    | --git            | false   | true, false | Initialise a git repository                  |
    | --skipInstall    | false   | true, false | Install project dependencies                 |
    | --packageManager | npm     | npm, yarn   | Package manager to use to install dependence |

- Generate a new component:\
    `muse (g)enerate <component> <component_name>`

    Components available: `command` and `event`\
    Component name supports relative path, e.g: `admin/ban` will create a ban `command` inside the `admin` folder

## Installation Instructions

1. Fork this repo
2. Clone your fork to your local machine
3. CD into the bot's root directory
4. Run `npm install` or `yarn`

OR

1. Run `npm install -g muse-cli` or `yarn global add muse-cli`
2. Run `muse new project-name typescript [--git] [--skipInstall] [--packageManager=(npm/yarn)]`

THEN FOR EITHER

1. Copy your [discord token](#getting-a-discord-bot-token) and [YouTube API Key](https://console.cloud.google.com/apis/library/youtube.googleapis.com?id=125bab65-cfb6-4f25-9826-4dcc309bc508) into a `.env` file in project root folder
```
TOKEN=bot_token
YOUTUBE_API_KEY=api_key
```
2. Set a command prefix in into [muse.json](muse.json)
3. Run `npm build` or `yarn build` or `tsc -b`
4. Run `npm dev` or `yarn dev` and if you do, skip the next step
5. Run `npm start` or `yarn start` or `node dist/index.js`

## Command File Template

```js
@Command({
    name: '', // The name of the command
    aliases: [], // Add aliases inside the array (Optional)
    category: '', // Specify which category this command belongs to (Optional)
    usage: '', // Specify the arguments taken by the command (Optional)
    description: '', // A short description about your command (Optional)
    permissions: [], // Add permissions required to run the command (Optional)
    overrideDefaultPermCheck: false // Whether to ignore default permission check (Optional)
})
default class implements CommandExecutor {

    execute = async (message: Message, args: string[]): Promise<boolean> => {
        // Command code in here
        return true;
    }

}
```
OR

Use `muse generate command <command_name>` to generate boilerplate for a command

## Event File Template

```js
@Event('') // The name of the event
default class implements EventListener {

    listen = async (/* Pass in appropriate arguments for the event name passed in the decorator */) => {
        // Event code in here
    }

}
```
OR

Use `muse generate event <event_name>` to generate boilerplate for an event

## Getting a Discord Bot Token

- Head on over to [Discord's Developer Page](https://discordapp.com/developers/applications/)
- Sign in with your Discord account, if you are not already signed in
- Click the "New Application" button
- Give the application a name
- On the "General Information" Tab, give your application an avatar image
- Click the bot tab on the left hand side menu
- Then click "Add Bot" & confirm by clicking "Yes, Do it"
- Finally, copy the bot token

Note: Do NOT share your bot token with anyone!

![Bot Token Tutorial Image](./assets/bot_token_tutorial.png)