# Translatr

A modern and intuitive i18n tool. Translatr simplifies i18n for developers and translators. It uses the [Play Framework](http://www.playframework.com) to translate your projects. Importing conf/messages.locale files allows easy locale creation.

[Demo Installation](http://translatr.resamsel.com/)

# Features

1. Translation management within projects
1. Easy upload and download of locales/translations
1. User management externalised (Facebook, Google, Twitter, Github)
1. Allow others to contribute to your project (developers, translators)
1. Command line interface allows scripting integration

# Translation Management

Create your own project along with your locales and keys within Translatr. Add translations using two different views for developers (key oriented) and translators (locale oriented).

# Bulk operations

Easily import your existing i18n files into your locale. Translatr will create all keys and translations for you. You can then export your locales into separate files. Using the CLI also increases productivity -- it does the importing/exporting for you.

## Supported Files for Import/Export

1. Java Properties
1. Play Messages
1. Gettext PO files

# User Management

This is not yet another platform where you need a user account. Just use your existing Facebook, Google, Twitter, Github account and start working.

# Collaboration

With the ability to add project members it's getting easier to collaborate on multiple projects. You can also see what others have done in your project.

# Command Line Interface

The Command Line Interface allows to manage translations through the command line. Operations can be used in build scripts to automatically retrieve the latest translations.

## Installation

Paste this at a terminal prompt:

```
curl -fsSL https://raw.githubusercontent.com/resamsel/translatr/master/install.sh | bash
```

## Usage

To use Translatr CLI we need a .translatr.yml config file. Create one in any directory that you want to enable the CLI. Translatr will then use that file as configuration.

### Example .translatr.yml for Play messages

```
translatr:
  endpoint: http://localhost:9000
  access_token: <access token>
  project_id: <project ID>
  pull:
    file_type: play_messages
    target: conf/messages.?{locale.name}
  push:
    file_type: play_messages
    target: conf/messages.?{locale.name}
```

Create a new access token (profile -> access tokens) and enter it in .translatr.yml.

![User Access Token](docs/images/user-access-token.png "User Access Token")

Then, create a project in the web GUI and enter the project ID (40 character UUID in the URL, i.e. http://localhost:9000/project/**6f1ee0a7-b5d1-4c7f-8e4d-46c09fece220** -> project ID: **6f1ee0a7-b5d1-4c7f-8e4d-46c09fece220**) in .translatr.yml.

### Pushing

By pushing you send the matching messages files to the given endpoint, creating locales if needed.

```
translatr push
```

This will overwrite all existing messages, if any. No existing keys/locales will be removed, this is not a sync operation.

### Pulling

By pulling you download all locales into separate files into the configured files (translatr.pull.target key).

```
translatr pull
```

This will overwrite any existing files locally. All known locales will be downloaded.
