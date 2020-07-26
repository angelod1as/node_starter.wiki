> Scripts section explained at project Readme.

## Dependencies

- dotenv: loads `.env` files
- express: makes all the server _magic_ happen
- express-async-errors: async/await in express
- rate-limiter-flexible: protects the server from DDoS and brute force
- typeorm: ORM (object-relational mapping): language agnostic server communication
- uuidv4: generates unique ids

## Dev Dependencies

### Babel & Typescript

- typescript: types!
- @babel/cli, core, env & node: Needed package for Babel transpile.
- @babel/preset-typescript: Preset for typescript usage
- @babel/plugin-proposal-class-decorators: Allows Typescript @decorators
- babel-plugin-transform-typescript-metadata: usage with decorators
- @babel/plugin-proposal-class-properties: Transforms static class properties as well as properties declared with the property initializer syntax. [Source](https://www.npmjs.com/package/@babel/plugin-proposal-class-properties)
- babel-plugin-module-resolver: best pathing, see [source](https://github.com/tleunen/babel-plugin-module-resolver)


### Eslint

All below: configuration for `eslint` and `typescript`, using `airbnb` as base.

- eslint
- eslint-config-airbnb-base
- eslint-plugin-import
- eslint-import-resolver-typescript
- @typescript-eslint/eslint-plugin
- @typescript-eslint/parser

Working alongside `eslint` is `prettier`:

- prettier
- eslint-plugin-prettier
- eslint-config-prettier

### Others

- jest: testing tool
- ts-jest: `jest` with `typescript`
- ts-node-dev: like `nodemon` but for `typescript` and `node`
- tsconfig-paths: best pathing (`paths` in `tsconfig`), eg `@module/file.ts` instead of `src/path/to/file/file.ts`

