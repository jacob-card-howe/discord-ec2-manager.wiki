# **Welcome to the Discord EC2 Manager Wiki!**

## Introduction
The Discord EC2 Manager project is exactly what the name would suggest -- a project that allows users to manipulate the state of Amazon Web Services EC2 instances from their discord server of choice. This project spawned from a love for multiplayer videogames, and a desire to no longer be the gatekeeper to my friends' entertainment. The commands, at their core, aim to be simple and intuitive enough for even your most tech illiterate server-mates to understand, while simultaneously offering enough customization to make seasoned Cloud Engineers happy.
___

## Getting Started
Before diving into the docs, there's an important distinction that should be made surrounding commands and how they are mentioned throughout this Wiki's various pages; that distinction of course is the one between a _**Discord**_ command, and a **_Bot_** command.

### Discord Commands
_**Discord**_ Commands will _ALWAYS_ be ran from within a Discord Server, and will _ALWAYS_ be prefixed with an exclamation point (`!`). Discord Commands _CAN SOMETIMES_ accept additional parameters, however some do not, please refer to your desired command's documentation for more information. 

**_Example Discord Command_**: `!stop -i i-abcde123456`

**_Example Discord Command 2_**: `!create -sn subnet-abcde123456 -sg sg-abcde123456 -in MyAwesomeIamRoleName -svc MyServiceName`

### Bot Commands
_**Bot**_ Commands will _ALWAYS_ be passed in at the bot's initial start up in the form of parameter flags. Bot commands, with the exception of `TokenId (-t)` and `ChannelId (-c)`, _CAN ALWAYS_ be overwritten by a Discord Command after the `discord-ec2-manager` bot has been launched if the correct parameters are passed along. 

**_Example Bot Command via Ubuntu CLI_**: `./discord-ec2-manager -t 1a2b3c4d5e6f7g8h9i1a2b3c4d5e6f7g8h9i -c 1234567890 -i i-abcde123456`
___
## Installation Guides
There are two main ways to "install" the bot and get it up and running, both are detailed in separate documentation pages below:
* [Locally (CLI)](https://google.com)
* [Amazon Web Services ECS Fargate (Docker)](https://google.com)'
___

## Documentation
| **_Discord_ Commands** | **_Bot_ Commands** |
|----------------------|------------------|
| [Command List & Pages](https://google.com) | [Parameter Flags & Explainations](https://google.com) |
___

## Discord EC2 Manager Resources
_Coming soon_
___

## External Resources
_Coming soon_