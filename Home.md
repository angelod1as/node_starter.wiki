Welcome to the node_starter wiki!

Here I put very detailed info about what packages the project use and why.

Good reading!

# About the project

This is a Node server template. It's meant to be destroyed and rebuilt. I did it this way because I thought it was the best way, I might be wrong but I also might be right.

The folder structure is rather complex, so I advise you read through the *very detailed* [files explanation section](https://github.com/angelod1as/node_starter/wiki/Files-explanation).

If you want to know why I use this or that package, read [the Package.json walkthrough](https://github.com/angelod1as/node_starter/wiki/Package.json-walkthrough)

## Implementations

In this template, there are a few pre-made implementations.

- A Redis-based cache provider
- Two e-mail providers: Ethereal (development) and Amazon SES
- A e-mail template provider using handlebars
- Two storage providers: disk (dev and temporary storage) and Amazon S3

You can add/remove any of them knowing that you'll need to change other files, mainly those that connect the providers with the rest of the server... but that's easy if your IDE shows those kinds of "missing file" errors.

## Modules

In this template, there is a `user` module already implemented with the following services:

- Authenticate user (via JWT)
- Create user
- Reset password
- Send "forgot password" e-mail
- Show profile
- Update profile
- Update user avatar