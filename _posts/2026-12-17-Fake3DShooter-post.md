---
layout: post
title: "Set Up The Game Screen With AI (Antigravity) | Fake 3D Shooter Diary #2"
date: 2026-12-17
categories:
 - fake-3d-shooter
tags:
 - Godot
 - Gemini
---

## Clear Background to Transparent

- **All Images Background Need to Have A Solid Color**

  Generated images don't have transparent backgrounds.(Nowadays, it maybe be possiable using Nano Banana 3.) So it's much easier to remove the background if we use a solid color(like green or purple).This is important. 

- **Using image Software or Using Antigravity Make Tool of Clear Background**

  We can use tools like Photopea to remove the background, but it takes a lot of time. Another approach I found is asking Antigravity to build a custom background remove tool for us. That makes the process much easier, though building the tool consumes a lot of tokens. While generating the tool, Antigravity is usually unavailable for a while.

## Create Godot Project with MCP

- **Create Godot Project**

  We install [Godot](https://godotengine.org/zh-tw/) and create a new project.

- **Add MCP plugin for Antigravity**

  I use [Godot MCP Native](https://store.godotengine.org/asset/yurineko73/godot-mcp-native/) to connect and work with Antigravity.

## Let AI Help us to Set Up the Screen (Using More Token or Do It Yourself)

- **Let Antigravity Set Up the Game Screen from Images**

  I ask Antigravity to control Godot via MCP to build the game screen using the reference images. It worked really well! The result was vary close to the reference, and if certain images were missing, it even generated new ones to fill in the gaps. That was really surprising.

- **You Can Modify Structure**

  Finally, we need to check the node structure and adjust things-usually like positions. Because parent node is always at zero(0,0), we don't always want everything placed there. We also need to create separate scenes for player, enemys, bullets, hand grenades and spike rollers, etc.

  ![reference]({{'/assets/images/2026-12-17.png'|relative_url}})