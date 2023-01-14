Some of the core concepts of our code for developers planing to build upon or in general work with our codebase.  
Make yourself familiar with our [Code of Conduct](../blob/main/.github/CODE_OF_CONDUCT.md), [Contribution Guidlines](../blob/main/.github/CONTRIBUTION.md) and our [Security Policy](../blob/main/.github/SECURITY.md)!

## Scripts

Currently there are 4 scripts [definied](../blob/main/package.json) for this project.  
You can run them by using `npm run [script name]`

- `prettify` to let eslint and prettier look over the code and enforce the specified beauty standards
- `build` to compile the TypeScript to JavaScript code with the [tsconfig.json](../blob/main/tsconfig.json)
- `run` to run the main script (`start.js`)
- `start` as a shorthand for `build` and then `run`
- `prepare` to enable husky for pre-commit prettify

## Logging

We're using winston as logger to log all the important infos instead of the typical `console.log("")`.  
This gives us a lot more clearity and order.  

To use it just import the logger from the `logger.ts` somewhere in the `src` folder and use `logger.debug("xy")` (or with any other loglevel like `logger.warn()` or `logger.error()`).  

You can set the level of detail you want in the `src/config.ts` file to be for example `error`, `warn`, `info` or `debug` (in order of importance). All the other levels can be found [here](https://github.com/winstonjs/winston#logging).
The error messages will also be stored in the `logs` folder.

## Running a development branch with Docker

This explains how you run a branch of your code with docker. For example on a Raspberry Pi if you have to do some long time testing and don't want to let your work station run 24/7. For quick tests just use `npm run start`.  
Prerequisites: You have `docker` and `docker-compose` installed on your system and access to it.  
Note: You may have to use `docker-compose` in the commands instead of `docker compose`.
Steps _(things in brackets are the jambo examples you have to replace)_:

1. Clone your repository in any directory and change into it.  
`git clone [https://github.com/Cowoding-Jams/Jambo.git] && cd [Jambo]`
2. In the created directory create a file called `docker-compose.yml`.  
`touch docker-compose.yml`
3. Add the following to the `docker-compose.yml` and add your secrets.

    ```yml
    version: "3.3"

    services:
    bot:
        build: ./
        image: local/[jambo]
        container_name: "[jambo-container]"
        restart: always
        environment:
        - TOKEN=[YOUR_TOKEN_HERE]
        - DEFAULT_GUILD=[GUILD_ID]
        volumes:
        - "./data:/app/data"
    ```

4. Create the `data` directory.  
`mkdir data`
5. Build the container.  
`docker compose build`
6. Start the instance.  
`docker compose up -d`

### To update the instance

1. In the directory pull the latest code.  
`git pull`
2. Rebuild and start everything.  
`docker compose build && docker compose up -d`
