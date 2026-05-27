## Modrinth

Apply for an API key from [Pats](https://modrinth.com/settings/pats) and set permissions as shown in the images

![Modrinth Pats](https://github.com/404Setup/ModPublish/blob/master/image/modrinth_token_page.png?raw=true)

![Modrinth Pats](https://github.com/404Setup/ModPublish/blob/master/image/modrinth_token_page_2.png?raw=true)
After clicking `Create PAT`, click to copy the API Token starting with `mrp_`, save it and fill it into the ModPublish
settings.

## Curseforge

For Curseforge, you need to apply for two Tokens: **API Token** and **Studio Token**.

Apply for **Studio Token** from [here](https://console.curseforge.com/?#/api-keys)

![Curseforge Studio Token](https://github.com/404Setup/ModPublish/blob/master/image/curseforge_studio_token.png?raw=true)

If the API Token is not displayed after registration, please leave and return to this page after a few minutes. It will
be used for dependency validation.

Apply for **API Token** from [here](https://authors.curseforge.com/#/settings/api-tokens), they are similar to UUIDs. It
will be used for file uploads and version creation.

## Github

Please apply from [Fine-grained personal access tokens](https://github.com/settings/personal-access-tokens) and
configure permissions as shown in the image.

![Github PAT](https://github.com/404Setup/ModPublish/blob/master/image/github_token.png?raw=true)

Token should start with `github_pat_`.

## Gitlab

TODO

# Fill in API Tokens and ModID

If you want to use the same API Token across multiple projects, you should fill them in at the following location in
IDEA: `Settings | Tools | ModPublish: Global Settings`

You also need to add ModIDs in `Project | Tools | Configure ModPublish for Project`. The `API Token` you fill in here
will override the global `API Token`.

# Get ModID
The ModID here is not the modid used by your mod in fabric/forge/neoforge, but refers to the project ID of your mod on modrinth and curseforge.

## Modrinth
![Modrinth ProjectID](https://github.com/404Setup/ModPublish/blob/master/image/get_modrinth_modid.png?raw=true)

## CurseForge
![CurseForge ProjectID](https://github.com/404Setup/ModPublish/blob/master/image/get_curseforge_modid.png?raw=true)

# About API Token Security

I cannot completely guarantee its security. What you need to do is not share the following information with others:

- The `workspace.xml` file in the project's `.idea` directory
- IDEA's global configuration files
- Any of your API Tokens

Additionally, the API Token will generate an encryption key based on your environment and use this encryption key to
process the API Token, encrypting and decrypting it when needed.
If hardware information, system information, and JVM change, the old API Token will immediately become invalid and
unreadable. Therefore, please open settings to back up or generate new API Tokens before making any changes to prevent
operation interruption.

Do not run software from unknown sources, and do not actively calculate encryption keys and share them with others!
If you believe your API Tokens have been leaked, please revoke them immediately and regenerate new ones.

If they support fine-grained permission configuration, please do so and do not add extra permissions.