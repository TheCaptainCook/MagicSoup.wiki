# MagicSoup Plugin Wiki

Welcome to the MagicSoup plugin wiki! This comprehensive guide will help you understand and use all features of the plugin.

## Table of Contents
1. [Installation](#installation)
2. [Features](#features)
3. [Commands](#commands)
4. [Permissions](#permissions)
5. [Configuration](#configuration)
6. [Recipe](#recipe)
7. [Effects](#effects)
8. [Troubleshooting](#troubleshooting)

## Installation

1. Download the latest version of MagicSoup.jar
2. Place the jar file in your server's `plugins` folder
3. Restart your server
4. The plugin will generate a default configuration file

## Features

- Custom magical soup item with special effects
- Boss bar display showing remaining effect duration
- Configurable effects and durations
- Permission-based access control
- Custom crafting recipe
- Simple and intuitive commands

## Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/magicsoup give [player]` | Give magical soup to a player | magicsoup.admin |
| `/magicsoup reload` | Reload the plugin configuration | magicsoup.admin |
| `/magicsoup recipe` | Display the crafting recipe | None |

## Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| magicsoup.use | Allows using the magical soup | true |
| magicsoup.create | Allows crafting the magical soup | true |
| magicsoup.admin | Access to administrative commands | op |

## Configuration

The configuration file (`config.yml`) allows you to customize various aspects of the plugin:

```yaml
settings:
  effect-duration: 300 # Duration in seconds
  boss-bar:
    color: PURPLE    # Available colors: BLUE, GREEN, PINK, PURPLE, RED, WHITE, YELLOW
    style: SOLID     # Available styles: SOLID, SEGMENTED_6, SEGMENTED_10, SEGMENTED_12, SEGMENTED_20
    title: '&5Magic Soup Effect'
  effects:
    - SPEED:2        # Effect:Level
    - JUMP_BOOST:2
    - NIGHT_VISION:1
```

### Boss Bar Colors
- BLUE
- GREEN
- PINK
- PURPLE
- RED
- WHITE
- YELLOW

### Boss Bar Styles
- SOLID
- SEGMENTED_6
- SEGMENTED_10
- SEGMENTED_12
- SEGMENTED_20

## Recipe

The Magic Soup requires the following ingredients:
```
[ ] [B] [ ]
[R] [O] [G]
[ ] [L] [ ]

B = Water Bucket
R = Glowstone Dust
O = Bowl
G = Glow Stone
L = Lapis Lazuli
```

## Effects

When consumed, the Magic Soup provides:
1. Speed II (2x movement speed)
2. Jump_Boost II (2x jump height)
3. Night Vision

Effects last for the duration specified in the configuration (default: 300 seconds).

## Troubleshooting

### Common Issues

1. **Plugin doesn't load**
   - Verify server version compatibility (requires 1.21.4)
   - Check console for error messages
   - Ensure Java 21 or higher is installed

2. **Recipe doesn't work**
   - Ensure all ingredients are placed exactly as shown
   - Check if player has magicsoup.create permission
   - Verify recipe hasn't been disabled in configuration

3. **Effects don't apply**
   - Check if player has magicsoup.use permission
   - Verify effect configuration in config.yml
   - Look for error messages in console

### Support

If you encounter any issues:
1. Check this wiki's troubleshooting section
2. Review server logs for error messages
3. Open an issue on the GitHub repository
4. Join our Discord server (Work in Progress) for community support

## Development

For developers interested in contributing or extending the plugin:

### API Version
- Spigot API: 1.21.4
- Java: 21+

### Building from Source
1. Clone the repository
2. Install Maven
3. Run `mvn clean package`
4. Find the compiled jar in `target/`

### Project Structure
```
src\main\java\github\com\thecaptaincook\magicSoup
├── MagicSoup.java (Main class)
├── listeners/
│   └── SoupConsumptionListener.java
├── commands/
│   └── SoupCommand.java
├── recipes/
│   └── SoupRecipe.java
└── utils/
    └── BossBarManager.java
```