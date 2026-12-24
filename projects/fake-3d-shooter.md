---
layout: page
title: Fake 3D Shooter
permalink: /projects/fake-3d-shooter/
---

# Fake 3D Shooter

## About This Project

This project explores how to create
a fake 3D shooting game using Unity.

AI tools are used to assist with
game development and asset creation.

## Development Details

- Game Engine: Godot
- Programming: GDScript
- AI Tools: Gemini, Antigravity
- Project Type: Fake 3D Shooter

## Development Diary

{% assign project_posts = site.categories['fake-3d-shooter'] %}

{% for post in project_posts %}
- [{{ post.title }}]({{ post.url | relative_url }})
  <small>{{ post.date | date: "%Y-%m-%d" }}</small>
{% endfor %}
