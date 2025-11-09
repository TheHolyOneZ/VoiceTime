# VoiceTime
The Voice Time Tracking System is a comprehensive Discord bot extension that monitors and rewards users based on their time spent in voice channels. This system provides detailed statistics, leaderboards, and an automated role reward system.
> 💡 **Built for the Zygnal Ecosystem — to download and use this extension, you must be part of the Zygnal Ecosystem.**  
> This extension (cog) is part of the **Zygnal Ecosystem** and is only available through its supported platforms.  
> You can use it with:  
> - The **[Discord Bot Framework](https://github.com/TheHolyOneZ/discord-bot-framework)** — ideal for developers who want full control and flexibility *(includes an integrated extension marketplace)*, or  
> - The **[ZygnalBot](https://zygnalbot.de)** — a prebuilt, plug-and-play Discord bot *(also includes an integrated extension marketplace)*.  
>
> Browse and install extensions at [zygnalbot.com/extension](https://zygnalbot.com/extension).  
> For help or community discussions, join us on Discord: [discord.gg/sgZnXca5ts](https://discord.gg/sgZnXca5ts)
# Voice Time Tracking System

## Overview

The Voice Time Tracking System is a comprehensive Discord bot extension that monitors and rewards users based on their time spent in voice channels. This system provides detailed statistics, leaderboards, and an automated role reward system.

## Features

### 📊 Detailed Voice Statistics
- Track total voice time for each user
- Monitor voice sessions and average session length
- Record per-channel statistics
- View current voice sessions in real-time

### 🏆 Role Rewards System
- Automatically assign roles when users reach voice time milestones
- Customizable time requirements for each role
- Optional announcement messages when users earn roles
- Manual verification and assignment of roles

### 📈 Leaderboards & Rankings
- View top users by total voice time
- See who has the most voice sessions
- Find users with the longest average sessions
- Channel-specific statistics

### ⚙️ Administration Tools
- Reset voice data for specific users or the entire server
- Configure announcement channels for role rewards
- Easily add or remove role rewards

## Commands (Hybrid = Supports Slash and Custom Prefix)

### User Commands
- `!voice [@user]` - Shows voice time with role progress
- `!voiceleaderboard` - Shows top users by voice time
- `!channelstats [channel]` - Shows statistics for a voice channel
- `!voicestats [@user]` - Shows detailed voice statistics
- `!voiceroles` - Lists all voice time role rewards
- `!voicetop [category] [limit]` - Shows top users by different metrics
- `!voiceactivity [@user]` - Shows voice activity trends
- `!voicehelp` - Shows help for all voice time commands

### Admin Commands
- `!voicerole @role 10h [#channel]` - Set up role rewards (#channel is announcement channel)
- `!removevoicerole @role` - Remove a role reward 
- `!setannouncechannel #channel` - Set announcement channel  (only needed if you didnt set it when setting up the role reward)
- `!resetvoice [@user]` - Reset voice data
- `!voicecheck @user` - Manually checks and grants roles

## Time Format Examples
- `10s` - 10 seconds
- `5m` - 5 minutes
- `2h` - 2 hours
- `1d` - 1 day
- `1d12h30m` - 1 day, 12 hours, 30 minutes

## Setup Guide

### Prerequisites
- Discord.py bot with proper permissions
- Bot must have "Manage Roles" permission
- Bot's role must be higher than the roles it will assign

### Installation
1. Place the `VoiceTime.py` file in your bot's extensions folder
2. Load the extension with your bot's load command
3. Set up role rewards with `!voicerole @role time`

### Example Setup
```
!voicerole @VoiceNewbie 1h
!voicerole @VoiceEnthusiast 10h
!voicerole @VoiceMaster 24h
!setannouncechannel #achievements
```

## Role Reward Configuration

The system allows for multiple role rewards at different time thresholds:

| Role | Time Required | Description |
|------|---------------|-------------|
| Voice Newbie | 1 hour | For users just starting out |
| Voice Regular | 10 hours | For regular voice users |
| Voice Enthusiast | 24 hours | For dedicated voice users |
| Voice Veteran | 100 hours | For the most dedicated users |

## Screenshots

![Voice Stats Example](https://zygnalbot.de/images/stats.png)
*Example of the voice stats command*

![Leaderboard Example](https://zygnalbot.de/images/leaderboard.png)
*Example of the voice leaderboard*

![Role Reward Example](https://zygnalbot.de/images/reward.png)
*Example of a role reward announcement*

## Troubleshooting

- **Roles not being assigned**: Ensure the bot has "Manage Roles" permission and its role is higher in the hierarchy than the roles it's trying to assign.
- **Statistics not updating**: Make sure users are properly joining and leaving voice channels, not just muting/deafening.
- **Commands not working**: Check that the bot has proper permissions in the text channels where commands are used.

## Credits

Made by TheHolyOneZ
