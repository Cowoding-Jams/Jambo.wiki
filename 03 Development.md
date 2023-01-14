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
