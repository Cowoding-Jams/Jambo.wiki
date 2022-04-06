This page is divided into 2 big categories for two different groups of people.
- The ["Configuring and running the bot"](#configuring-and-running-the-bot) section is mostly dedicated to people who may be new to all this and just want to use the bot we created on their own server.
- The ["Development"](#development) part is there to help other developers work on their own version of the bot and create truely amazing things.

# Setup and Usage
First things first: to run the bot on your own you need the `node.js` framework installed on your system.

## Configuring and running the bot
1. Start by creating a Bot on the Discord Developer Portal with the necessary scopes (`bot`, `applications.commands`) and permissions.
2. Add the necessary informations from there to the `.env_sample` and rename it to `.env`.
3. Run `npm i` via the console in the directory to install all the dependencies.
4. And use `npm run start` to build the project and run it.

## How to use the ...

### Poll system


### Role system

# Development
## Working with our system 
This should give you an overview over the important things to know to use our codebasis.

### Scripts
Currently there are 4 scripts [definied](https://github.com/Cowoding-Jams/Jambo/blob/main/package.json) for this project.  
You can run them by using `npm run [script name]`   
- `prettify` to let eslint and prettier look over the code and enforce the specified beauty standards 
- `build` to compile the TypeScript to JavaScript code with the [tsconfig.json](https://github.com/Cowoding-Jams/Jambo/blob/main/tsconfig.json)
- `run` to run the main script (`start.js`)
- `start` as a shorthand for `build` and then `run`
