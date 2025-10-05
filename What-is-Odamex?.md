Odamex is a free and open source port for the classic first-person-shooter [Doom](http://doomwiki.org/wiki/Doom) (and other games which run on its engine).

The goal of Odamex is to emulate the look and feel of the original Doom gameplay while offering a broad expanse of modern features, personal configuration, gameplay options, and editing features. Odamex can run on a wide range of operating systems and hardware, so players should be able to play on almost any platform.

Odamex is available under the terms of the GNU General Public [[License]], version 2.

# Our Mission

Odamex is an open-source Doom engine built to deliver the best of classic multiplayer: fast, stable, and endlessly replayable. It also supports single-player experiences for those who want to enjoy Doom on their own terms.  

Born from the spirit of [id Software’s](https://idsoftware.com/) 1993 masterpiece and its 1997 open-source release, Odamex carries forward the values that have defined the Doom community for decades: openness, portability, and collaboration.  

Our mission is to preserve and enhance the authentic Doom experience by combining modern client/server multiplayer with cross-platform support, accessible tools, and thoughtful quality-of-life improvements for solo, cooperative, and competitive play. We aim to promote these ideals to the Doom community through open development, shared knowledge, and a commitment to keeping classic gameplay alive for players everywhere.

# How does Odamex work?

## How Odamex Works

Odamex is a **source port** of the classic *Doom* engine, rebuilt and extended to support **modern multiplayer networking, cross-platform compatibility, and open community development** while remaining faithful to the original gameplay.

### Client/Server Architecture
At its core, Odamex uses a **true client/server model**, similar to modern online games, rather than the old peer-to-peer networking used by early Doom ports.  
- **Servers** host the game world, maintain the official game state, and handle all logic and player synchronization.  
- **Clients** connect to a server over the internet or LAN, sending player input and receiving updates about the world.  

This structure provides **low-latency, reliable multiplayer** that can support dozens of players across the globe with minimal desyncs or dropped connections. It also allows players to **join a game in progress**, something that was impossible in the original Doom.

### Cross-Platform and Open Source
Odamex is written in portable C++ and designed to run on **Windows, macOS, Linux, and even legacy systems**. It uses open-source libraries for graphics, sound, and networking, and all its code is available for anyone to inspect, modify, and contribute to.  

This means developers and hobbyists can easily build custom versions, create new features, or help maintain official releases.

### Compatibility and Key Features
Odamex aims to preserve the authentic *Doom II* feel while supporting modern gameplay and technical enhancements. Some of the key features of Odamex include:  

- **Broad Compatibility** with classic and modern standards such as **MBF, MBF21, ID24, Boom, and DeHackEd**, ensuring that most WADs and mods work seamlessly.  
- **32-bit True Color Renderer** with support for **widescreen resolutions** and aspect ratio correction, allowing the game to look its best on modern displays while retaining the original aesthetic.  
- **Uncapped Framerate**, providing smoother gameplay without sacrificing the classic timing and feel of Doom’s movement and combat.  
- **Lag Reconciliation and Unlagged Gameplay**, allowing players from across the world to compete on equal footing by compensating for network latency in real time.  
- **On-the-Fly WAD Loading**, a rare feature that lets players and servers switch map packs or resources instantly without restarting the engine.  
- **In-Game WAD Downloading**, making it easy for players to automatically download required files when joining a server.  
- **Support for Up to 255 Simultaneous Players**, offering large-scale events and matches far beyond the original engine’s limitations.  
- **Demo Compatibility and Recording**, with faithful playback of vanilla Doom demos and accurate synchronization across versions, preserving speedruns and match replays with precision.  
- **New Game Modes** that expand upon the traditional Doom experience, including **Survival Co-op**, **Team Deathmatch**, **Last Man Standing**, **Capture the Flag**, and the popular **Horde Mode**, which challenges players to survive waves of monsters together.  

Odamex combines these features with its robust client/server networking and open-source foundation to provide one of the most complete and accessible ways to play Doom online and offline.

Players can use the **built-in launcher** or third-party tools to browse public servers, join games, or run their own dedicated servers with custom settings.

### Community-Driven Development
Every feature, fix, and enhancement in Odamex is developed transparently and collaboratively. The community contributes code, maps, bug reports, and testing through open development platforms. This approach ensures Odamex remains stable, player-focused, and true to Doom’s fast, skill-based gameplay.

# Supported Games

Odamex supports the following Doom™ engine games:
* Doom / The Ultimate Doom
* Doom II
* Final Doom
* Chex Quest
* Hacx
* REKKR
* FreeDoom 1 and 2
* FreeDM