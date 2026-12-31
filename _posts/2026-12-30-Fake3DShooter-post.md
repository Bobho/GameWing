---
layout: post
title: "Create Turret Left & Right With AI (Gemini) | Fake 3D Shooter Diary #8"
date: 2026-12-30
categories:
 - fake-3d-shooter
tags:
 - Godot
 - Gemini
---

![reference]({{'/assets/images/2026-12-30-1.png'|relative_url}}){: width="48%" }
![reference]({{'/assets/images/2026-12-30-2.png'|relative_url}}){: width="48%" }
![reference]({{'/assets/images/2026-12-30-3.png'|relative_url}}){: width="48%" }
![reference]({{'/assets/images/2026-12-30-4.png'|relative_url}}){: width="48%" }

## Generate Turret, Broken & Explosion Images

- **Use the Original Turret from the Concept Image**

  Take the original turret assets generated earlier from the concept image.

- **Create a Broken Image**

  Use AI to generate a destroyed/broken version based on the original turret. 

- **Create an Explosion Sprite Sheeet**

  Use AI to generate an explosion sprite sheet. Usually, the first result isn't directly useable because it includes the turret inside the frames, so we need to ask AI to extract the explosion. The spacing between frames is also uneven, so I use `Photopea` to align and adjust each frame.

- **Make Explosion Animaion**

  Add `AnimatedSprite2D_Explosion` under the turret node.

## Change the Turret Shape

- **Change to a Circular Shape for Rotation**

  The original turret had a square base, which didn't look when rotating. So I generated both the intact and broken turret Images with a circular shape.

## Turret Shooting

- **Enemy Bullet**

  Create `EnemyBullet.tscn` and `EnemyBullet.gd` to spawn projecttiles when the turret fires. 

- **Shooting**

  Create `wall_turret.gd` to rotate the turret toward the player and handle shooting.

## Turret Death

- **Death**

  When the turret runout of health, it plays the explosion animation, switches to the broken image, and stops fire at the player.