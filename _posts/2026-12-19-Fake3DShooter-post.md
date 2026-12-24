---
layout: post
title: "Create Player Run Animation With AI (Gemini) | Fake 3D Shooter Diary #4"
date: 2026-12-19
categories:
 - fake-3d-shooter
tags:
 - Godot
 - Gemini
---

![reference]({{'/assets/images/2026-12-19.png'|relative_url}})

## Analyze the Player Idle Image 

- **Analyze the Player Idle Image with AI**

  To help AI understand what we want to do with the image, ask it to analyze the style, background color, shapes, pose and other details.

- **Change the Pose Based On Analysis**
  
  Once the AI understand the image, we can ask it to propose pose changes based on the analysis and output them as a list.

## Create a Vedio Prompt From the Analysis

- **Create a Prompt for Grnerating Video**
  
  This is important step. Generating a sprite sheet sequence directly is often unrealiable because continuous motion rarely succeeds on the first try. Video Model usually grasp continuous actions better, so generating a video first is often easier than generating a sequence directly. In my experience, ask the AI to write the vedio prompt and remoember to preserve the art style in Prompt.

- **Core Style and Requirements**

  A good prompt needs two parts: The core style to keep the output consistent and the specific changes we wants. Both are essential for image and video generation.

- **Save the prompt to `.md`**

  Saving prompts in an `.md` file make them easier to manage and revise. 

## Generate Vedio from the Prompt

- **Start New Chat for Video Generation**

  Paste the peompt into the AI to generate the video. However, this consumes a lot of tokens-often only about two vedios every 5 hours on plus plans. Because generation take time, stay focus to avoid mistakes and wasted attempts. 

## Convert Vedio to a Sequence

- **Use Photopea or a Custom Tool**

  The output is uaually an `.mp4` file. You can drag it into Photoea to inspect and extract a looping  sequence. Alternatively, I had Antigravity build a customer MP4-to-sequence tool, which the workflow much faster and save a lot of time.

## Reduce Sequence Frame Count

- **Use Photopea or a Custom Tool**

  Keeping every frame is too heavey, so need to reduce the frame count. Photopea can pick up frames manually,  but it is slow and awkward when you want precise frame reduction. Using a custom sequence-reduction tool built with Antigravity makes adjuesting frame counts much easier.

## Clear the Background to Transparent

- **Using Photopea or a Custom Tool**

  Photopea can remove backgrounds too, through it take a lot of time. If there is a mistake or you need to swap to a new video, redoing it manually is a headache. Using my custom background-removal tool is much smoother.

## Align the Run Frames with Idle Image

- **Use Photopea or a Custom Tool**

  Photopea can align both poses to the same canvas size. But as metioned earlier, it is slow and tedious. I had Antigravity build a custom Cnavas Tool to overlay two sequences and adjust their position and scale.


