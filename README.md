# YouTube publishing automation

**An n8n system that publishes Shorts and long videos for a language learning school, with approval, checks and error handling.**

## The problem

The school wanted to publish educational videos regularly. Uploading each file, filling in its details, adding the thumbnail and keeping track of what was already published took time away from teaching.

## The solution

The team places a finished video in a Google Drive folder and its details in a Google Sheet. The system checks the file, uploads it to YouTube, adds the thumbnail, confirms the result and moves the original file to a finished folder.

- Up to 5 Shorts a day, at fixed times
- A separate lane for long videos of up to 30 minutes

## How it works

```mermaid
flowchart LR
  A[Video in Drive<br/>details in Sheet] --> B[Check file<br/>and details]
  B --> C{Approved?}
  C -->|no| D[Wait and<br/>show reason]
  C -->|yes| E[Reserve row]
  E --> F[Upload in parts<br/>to YouTube]
  F --> G[Save video ID]
  G --> H[Add thumbnail]
  H --> I[Verify on YouTube]
  I --> J[Move original file]
```

## What makes it reliable

- **Never uploads the same video twice.** The video ID is saved right after the upload, and any row with signs of an earlier upload is checked instead of uploaded again.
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

I designed the process, built the workflow with AI coding tools, and tested it on real files.

## Source code

This workflow is connected to a client's channel, so its code is private. For an example of an n8n workflow you can download, see [Job application sender](https://github.com/miloudaas7-beep/n8n-job-application-sender).

[Back to my profile](https://github.com/miloudaas7-beep) · [LinkedIn](https://www.linkedin.com/in/miloudaazzab)
