# YouTube publishing automation

**An n8n system that publishes Shorts and long videos for a language learning school, with approval, checks and error handling.**

## The problem

Publishing several educational videos a day means uploading each file, filling in its details, adding a thumbnail and keeping track of what is already online. Doing this by hand is slow and easy to get wrong.

## The solution

The team places a finished video in a Google Drive folder and its details in a Google Sheet. The system checks the file, uploads it to YouTube, adds the thumbnail, confirms the result and moves the original file to a finished folder.

- Up to 5 Shorts a day, at fixed times
- A separate lane for long videos of up to 30 minutes

## How it works

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#E3F1EF','primaryTextColor':'#10273A','primaryBorderColor':'#1B5560','lineColor':'#5B8F95','clusterBkg':'#F4F8F8','clusterBorder':'#A9C9C6','titleColor':'#10273A','edgeLabelBackground':'#E3F1EF'}}}%%
flowchart TB
  subgraph P[Check]
    direction LR
    A[Video in Drive,<br/>details in Sheet] --> B[Check file<br/>and details] --> C[Check approval] --> D[Reserve row]
  end
  subgraph S[Publish]
    direction LR
    E[Upload in parts] --> F[Save video ID] --> G[Add thumbnail] --> H[Verify on YouTube<br/>and move file]
  end
  P --> S
```

## What makes it reliable

- **Protection against double uploads.** The video ID is saved right after the upload, and any row with signs of an earlier upload is checked instead of uploaded again.
- **Right file, right channel.** The system compares the file's checksum and confirms the YouTube channel before it starts.
- **Early validation.** Format, length, title, description and chapters are checked before the upload.
- **Large files in parts.** Long videos are sent in chunks, and each chunk is confirmed.
- **One run at a time.** A second run stops if another one is active.
- **People stay in control.** The sheet has a master switch, an approval mode and a daily limit.

## Size of the system

108 n8n nodes covering schedules, validation, chunked upload, thumbnails, publication and recovery.

## Built with

n8n · YouTube Data API · Google Drive API · Google Sheets API · JavaScript

## My role

I designed the process and built the workflow with AI coding tools.

## Source code

This workflow is connected to a client's channel, so its code is private. For an example of an n8n workflow you can download, see [Job application sender](https://github.com/miloudaazzab/n8n-job-application-sender).

**Need something similar for your business?** Write to [hello@brandscapestudio.com](mailto:hello@brandscapestudio.com?subject=Project%20request) or see [my other work](https://github.com/miloudaazzab).
