# Files explanation

> Why? Because you might ask "why does this folder exists?" or "what does this file does?"

[See the simplified file structure here](https://github.com/angelod1as/node_starter/wiki/Folder-structure).

## Root files walkthrough

- .gitignore: Ignores files and folders from git
- .env: It's imperative to have a `.env` file following `.env.example`. Fill the missing information before running server.
- .eslintignore: Ignores files and folders from eslint
- .eslintrc.json: Eslint configuration file
- babel.config.js: Babel configuration file
- jest.config.js: Jest configuration file
- ormconfig.json: Server Usage configuration file. Follow `ormconfig.example.json`.
- prettier.config.js: Prettier configuration file
- tsconfig.json: Typescript configuration file
- Insomnia.json: Import this file with [Insomnia Core](https://insomnia.rest/download/) and test the endpoints!
- package.json: see below

## Folders and files walkthrough

The list is ordered by folder complexity: from least complex to "absolute mess".

- **📁 tmp/**

  **Do not delete the temp folder**. It's used by upload services. It doesn't have `.gitkeep` files by mistake.

  You can delete files commited by mistake but not the folders inside it.

- **📁 src/**

  Where all code is located

  - **📁 @types/**

    Custom types for typescript. Name template: `_filename_.d.ts` (the `d` stands for `definition`).

  - **📁 config/**

      Add here default configuration for the whole project. All of the files are filled through `.env`.

    - **✏️ auth.ts**

      JWT secret and expiration date

    - **✏️ cache.ts**

      Cache configuration. In this file, Redis (but I might change)

    - **✏️ mail.ts**

      E-mail provider configuration, defauts to Ethereal.

    - **✏️ upload.ts**

      Configs upload folder with `multer` and AWS bucket

  - **📁 shared/**

    Files shared by whole project, without specific use or componentization.

    - **📁 infra/**

      These files open the server to the web. They're about infrastructure, like server:database communication (using `typeorm`) and routes & middlewares. It's here that the main `server.ts` file is located.

      - **📁 typeorm/**

        - **✏️ index.ts**

          Only opens connections with `typeorm`. Feeds on `ormconfig.json` from `root`.

        - **📁 migrations/**

          Every new change in database should be made using migrations to keep database integrity.

          To create a new migration, run `yarn typeorm migration:create -n name`, then edit file created inside this folder. The `name` has to be TitleCase and __very__ descriptive. Eg: `ChangeProviderFieldToProviderId`

          To run migrations and consolidate in server, run `yarn typeorm migration:run`

          To revert a migration, `yarn typeorm migration:revert`

    - **📁 errors/**

      - **✏️ AppError.ts**

        Handles errors through application instead of native JS error handler, making possible better error description.

    - **📁 container/**

      - **✏️ index.ts**

        Connects providers repositories with ORM using `tsyringe`.

      - **📁 providers/**

        Contains folders for providers. Important: the folders must be generic and not specific for service. Eg: instead of `Gmail Provider`, write a "Mail Provider` folder with the specific implementation (see below)

        - **✏️ index.ts**

          A simple file importing the providers.

        - **📁 <i>ServiceName</i>Provider/**

          This folder contains all information of the provider. This is an example for a fake service. For actual folders in this project, see next section.

          - **📁 dtos/**

            - **🛠 I<i>DoSomething</i>DTO.ts**

              Stores typescript Data Transfer Objects.

          - **📁 fakes/**

            - **🧪 Fake<i>ServiceName</i>Provider.ts**

              A copy of the provider with fake data for testing. Can't rely on other components (as testing good practices)

          - **📁 implementations/**

              Stores all possible implementations of provider. Eg: `EtherealMail` and `SES`, or `Disk Storage` vs `S3`. Useful when changing provider or while developing locally.

              - **✏️ <i>ImplementationName</i>Provider.ts**

                Interacts with database (CRUD or other)

          - **📁 models/**

            - **🛠 I<i>ModelName</i>Provider.ts**

              Store models and schemas for provider usage

          - **✏️ index.ts**

            Imports and connects providers with `tsyringe`

  - **📁 modules/**

    Here are the folders/files os specific relationships with the database. Repositories and Services should talk to the *📁 Providers* in *📁 Shared* folder.

    - **📁 _ModuleName_**

      The folder should have the associated module as its name. Eg: `users`, `notifications` or `appointments`.

      - **📁 dtos**

        - **🛠 I<i>DoSomething</i>DTO.ts**

          Stores typescript Data Transfer Objects.

      - **📁 infra**

          Files related to module infrastructure

        - **📁 http**

          Code accessible by external sources, like API calls.

          - **📁 controllers**

            Controllers that interact with services.

            - **✏️ <i>ControllerName</i>Controller.ts**

              Each file has a class with limited functions. They never manipulate database directly, just call the associated services.

          - **📁 middlewares**

            Express middlewares for this specific module.

            - **✏️ <i>MiddlewareName</i>.ts**

              File that interacts with Express as a middleware, eg: ensureAuthenticate.ts

          - **📁 routes**

            Exposes routes to HTTP.

              - **✈️ <i>filename</i>.routes.ts**

                Uses Express to expose routes and work with middlewares.

        - **📁 typeorm**

          Stores files that interact with database

          - **📁 entities**

            These files are schemas or models using TypeScript @descriptors.

            - **✏️ <i>Filename</i>.ts**

          - **📁 repositories**

            Stores repositories that execute database queries and actions

            - **✏️ <i>FileName</i>Repository.ts**

              Find, create, update and delete from database

      - **📁 providers**

        Specific module providers

        - **📁 providers/**

          Different from the aforementioned `provider` folder, this one interacts directly with the module and needs it's existance to survive.

          - **✏️ index.ts**

            Imports and connects providers with `tsyringe`

          - **📁 <i>ServiceName</i>Provider/**

            Contains all information of the provider.

            - **📁 dtos/**

              - **🛠 I<i>DoSomething</i>DTO.ts**

                Stores typescript Data Transfer Objects.

            - **📁 fakes/**

              - **🧪 Fake<i>ServiceName</i>Provider.ts**

                A copy of the provider with fake data for testing. Can't rely on other components (as testing good practices)

            - **📁 implementations/**

                Stores all possible implementations of provider. Eg: `BCryptHashProvider`.

                - **✏️ <i>ImplementationName</i>Provider.ts**

                  Interacts with database or service

            - **📁 models/**

              - **🛠 I<i>ModelName</i>Provider.ts**

                Store models and schemas for provider usage

      - **📁 repositories**

        Stores fake and repository interface

        - **📁 fakes**

          Has fake repository for testing

          - **🧪 Fake<i>FileName</i>Repository.ts**

            Find, create, update and delete from local array, for testing purposes.

        - **🛠 I<i>FileName</i>Repository.ts**

          Repository interface, typing all it's properties.

      - **📁 services**

        Stores services used by repositories, following Single Responsability Principle. Every file **has** to have it's test counterpart.

        - **✏️ <i>FileName</i>Service.ts**

          Has single property: `execute()`. It interacts with the request, formats and parses data, then responses accordingly.

        - **🧪 <i>FileName</i>Service.spec.ts**

          Tests service functionality using `jest`. Uses fake repositories and providers.

      - **📁 views**

        Stores possible views for module, like the handlebars file below for email-templating.

        - **✏️ <i>file_name</i>.hbs**

          Example file. This one is a handlebars file that serves as a template for the Mail service.