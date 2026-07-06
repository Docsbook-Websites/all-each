---
title: Getting Started with CraftDonations Minecraft Server
description: Learn how to set up your CraftDonations Minecraft server with unique mechanics and donation options for enhanced gameplay.
---

# Getting Started with CraftDonations Minecraft Server

## What you'll learn
- How to set up your CraftDonations Minecraft server.
- How to configure unique gameplay mechanics.
- How to enable donation options for players.

## Prerequisites
- **Minecraft Java Edition**: Version 1.19.2 or later.
- **CraftBukkit**: Version 1.19.2 or later.
- **Java Development Kit (JDK)**: Version 17 or later.
- **Basic knowledge of server management**: Familiarity with server files and command line interface.

## Steps to Set Up Your CraftDonations Server

1. **Download CraftBukkit**: Visit the official CraftBukkit website and download the latest version compatible with Minecraft 1.19.2.

2. **Install Java**: Ensure you have the Java Development Kit (JDK) installed. You can download it from the Oracle website. Verify the installation by running `java -version` in your command line.

3. **Create Server Directory**: Create a new folder on your computer where you want to host your server. Name it `CraftDonationsServer`.

4. **Place CraftBukkit in Directory**: Move the downloaded CraftBukkit .jar file into the `CraftDonationsServer` folder.

5. **Create Start Script**: In the `CraftDonationsServer` folder, create a new text file named `start.bat` (for Windows) or `start.sh` (for Mac/Linux). Add the following line to the file:
   ```
   java -Xmx1024M -Xms1024M -jar craftbukkit.jar nogui
   ```
   Adjust the memory allocation (`-Xmx` and `-Xms`) as needed.

6. **Run the Server**: Double-click the `start.bat` or execute `./start.sh` in your terminal. This will generate server files and folders.

7. **Accept EULA**: Open the `eula.txt` file generated in your server folder. Change `eula=false` to `eula=true` to accept the End User License Agreement.

8. **Configure Server Properties**: Open the `server.properties` file to customize your server settings. Set options like `server-name`, `max-players`, and `level-name` according to your preferences.

9. **Install CraftDonations Plugin**: Download the CraftDonations plugin from the official website. Place the plugin .jar file into the `plugins` folder in your server directory.

10. **Configure Donation Options**: Open the CraftDonations configuration file located in the `plugins/CraftDonations` folder. Set up donation tiers, rewards, and mechanics as per your server's unique gameplay.

11. **Restart the Server**: After configuring the plugin, restart your server to apply the changes.

12. **Invite Players**: Share your server IP address with friends or the Minecraft community to start playing on your customized CraftDonations server.

## Next Steps
- Explore more concepts in [Concepts](concepts.md).
- Get quick-start tips in [Quick Start Guide](guides/quick-start.md).