# Local Installation (CLI)
Running `discord-ec2-manager` locally is the easiest way to run this bot, however it does require that you leave your PC running to keep the bot's Discord Session open. If this proves to be problematic for you, [please take a look at our `AWS ECS Fargate Installation` guide](https://github.com/wiki/link/to/ecs/fargate/install). 

## Requirements
To run the `discord-ec2-manager` bot locally, there are a few requirements that must be fulfilled:
1. You _MUST_ have access to an AWS Account with permissions to manipulate EC2 instances
1. You _MUST_ have the AWS CLI V2 installed on your machine, and configured to use your credentials mentioned above
1. _OPTIONALLY_ if you'd like to build the executable yourself rather than pull it down from Github, you should install `go` version `1.17` or higher. 

## How-To Guide
### Step One: Getting the latest release
To get started with the `discord-ec2-manager` bot, you'll first want to navigate to the [Discord EC2 Manager project's release page](https://github.com/jacob-howe/discord-ec2-manager/releases).

Next up, you'll want to download either the `Source code (zip)` or the `Source code (tar.gz)` file, depending on what platform you're using to run the bot, and your preferred method of decompressing files

Once you've downloaded your compressed source code, unzip / decompress the file into a local folder that you have permissions in, and move on to [_Step Two: A flawless execution_](link_goes_here).

### Step Two: A flawless execution
As of writing (November 11th, 2021), there are two executables included with the `discord-ec2-manager` bot's source code:
1. [`discord-ec2-manager.exe (Windows)`](https://github.com/jacob-howe/discord-ec2-manager/blob/main/discord-ec2-manager/discord-ec2-manager.exe)
2. [`discord-ec2-manager (Ubuntu)`](https://github.com/jacob-howe/discord-ec2-manager/blob/main/discord-ec2-manager/discord-ec2-manager)
    
To run the bot locally, you'll want to open your platform's terminal of choice, and navigate to where you saved the project's source code in [_Step One: Getting the latest release_](link_goes_here).

Then, depending on your operating system, run the executable with _at least_ the `-t` and `-c` parameter flags specified.

**_Windows Example_**: `.\discord-ec2-manager.exe -t 1a2b3c4d5e6f7g8h9i0j1k2l3m4n5o6p7q8r9s0t -c 123456789`

**_Ubuntu Example_**: `./discord-ec2-manager -t 1a2b3c4d5e6f7g8h9i0j1k2l3m4n5o6p7q8r9s0t -c 123456789`

From there, you should be good to use the `discord-ec2-manager` bot either through [Discord Commands](link_to_discord_commands), or via [Bot Commands](link_to_bot_commands) on a bot reboot! 

# Amazon Web Services ECS Fargate Installation (Docker)
_Coming soon_