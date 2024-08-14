# 🏠 Home

Welcome to the **CustomCodex-Vespa** Wiki!

CustomCodex-Vespa is a comprehensive rental system for Vespas in the game. This project offers a robust solution for managing vehicle rentals, including pricing, durations, and insurance options.

# 📜 Project Overview

## Introduction

CustomCodex-Vespa is a FiveM resource for managing Vespa rentals in-game. It provides features for renting vehicles with various durations, handling rental cooldowns, and integrating insurance options.

## Features

- 🚲 **Rental Pricing and Durations**: Set custom prices and durations.
- ⏳ **Cooldown System**: Prevents frequent rentals.
- 📍 **Rental Marker and Blip**: Visual markers on the map.
- 🛡️ **Insurance Options**: Optional insurance coverage for rentals.
- 🔧 **Customizable Settings**: Easy configuration in `config.lua`.

## Technologies Used

- FiveM (GTA V Modding Framework)
- ESX (EssentialMode Extended)

# 🛠️ Roadmap

## Current Status

- **Version 1.0**: Initial release with core features including rental system and cooldown.
- **Version 1.1**: Upcoming features include enhanced insurance options and bug fixes.

## Planned Features

- 🛡️ **Enhanced Insurance Options**: Different coverage levels.
- 🚗 **Additional Vehicle Types**: Support for more vehicles.
- 🎨 **UI Improvements**: Better user interface for rental management.

## Timeline

- **Q1 2024**: Release Version 1.1 with enhanced insurance options.
- **Q2 2024**: Integration with additional vehicle types and UI improvements.

# ⚙️ Installation

## Requirements

- FiveM server with ESX framework installed.
- Access to server configuration files.

## Setup Instructions

1. **Download the Resource**
   - Clone the repository or download the latest release from GitHub.

2. **Add to Server Resources**
   - Place the `customcodex-vespa` folder in your server’s `resources` directory.

3. **Configure the Resource**
   - Edit `config.lua` to customize settings such as rental prices, durations, and marker coordinates.

4. **Start the Resource**
   - Add `start customcodex-vespa` to your server configuration file (`server.cfg`).

5. **Restart Your Server**
   - Restart your server to apply the changes.

# 🚀 Usage

## Getting Started

1. **Approach the Rental Marker**
   - Locate the Vespa rental marker on the map.

2. **Open Rental Menu**
   - Press `E` to open the rental menu.

3. **Select Rental Duration**
   - Choose the desired rental duration and confirm.

4. **Ride Your Vespa**
   - Enjoy your ride! Remember to return the Vespa before the rental time expires.

## Configuration

- **Rental Prices**: Adjust prices in `config.lua` under `Config.RentalPrices`.
- **Rental Durations**: Modify available rental durations in `Config.RentalDurations`.
- **Cooldown Settings**: Set cooldown periods in `Config.RentalCooldown`.


---

## How to Contribute

We welcome contributions to CustomCodex-Vespa! To contribute:

1. **Fork the Repository**: Create your own copy of the project.
2. **Create a New Branch**: Work on your feature or bug fix.
3. **Make Changes and Test**: Implement your changes and test thoroughly.
4. **Submit a Pull Request**: Provide a detailed description of your changes.

# 📚 Documentation

## Architecture

CustomCodex-Vespa is built with a modular architecture, separating configuration, client-side logic, and server-side logic to ensure scalability and maintainability.

## Common Issues

- **Issue: Vehicle not spawning**
  - **Solution**: Ensure the vehicle name is correct in `config.lua` and the vehicle is available on the server.

- **Issue: Rental cooldown not working**
  - **Solution**: Verify that `Config.RentalCooldownEnabled` is set to true and check the cooldown configuration.

# 🌐 Community

## Support

For support, please visit our [forum](https://vag.gg/threads/free-esx-codex-vespa-rental-script-v-01.27290/) or join our [Discord](https://discord.gg/AWR2PjPQe8) for discussions and assistance.

## Acknowledgements

- **Contributor 1**: For major contributions.
- **Library**: For providing essential tools and libraries.
