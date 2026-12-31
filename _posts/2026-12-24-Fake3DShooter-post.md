---
layout: post
title: "Create Player Run Shoot Animation With AI (Gemini) | Fake 3D Shooter Diary #7"
date: 2026-12-24
categories:
 - fake-3d-shooter
tags:
 - Godot
 - Gemini
---

![reference]({{'/assets/images/2026-12-24.png'|relative_url}})

## Create the Run-Shoot Image Prompt from the Analysis

- **Analyze the Run-Shoot Pose from the Idle Image**

  Analyze the running-and-shooting pose starting from Idle Image. At First, I tried using the shooting image, which not work well, so I want back to the Idel image for Analysis. Sometimes modifing a pose need trial and error. 

- **Create a Prompt Based on Analysis**

  There are two approaches: generate the run-shoot pose prompt first, or generate the the video prompt directly. As mentioned earlier, vedio generation consumes a lot of tokens, and I want to avoid failed generation-so I preferred locking down the pose first.

- **Generate the Run-Shoot Image**

  Generate the Run-Shoot image from prompt and refine it interative corrections. I adjusted the pose direction multiple times.

## Create the Run-Shoot Animaiton

- **Analyze the Run-Shoot Image**

  Give the AI the run-shoot image to analyze.

- **Create a Video Prompt Based on Analysis**

  Use the Analysis to write a video prompt and it as an `.md` file.

- **Generate the Run-Shoot Video**

  Use the video prompt to generate the run-shoot video.

## Make the Run-Shoot Sequence

- **Convert the Vedio to a Seruence and Find The Loop**

  Convert the video into a frame sequence with a tool and locate the looping segment.

- **Reduce the Sequence**

  Trim the loop sequence-usually around 16 frame works well.

- **Remove the Backbround Color to Make It Transparent**

  Remove the solid background color so the frames are transparent.

- **Adjust the Canvas**

  Align the run-shoot canvas with idle and shooting canvas. We need to stay careful about aligning every player animaitons.