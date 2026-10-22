# TikBulk

**Live site: [tikbulk.xsrazy.web.id](https://tikbulk.xsrazy.web.id)**

TikBulk is a free web tool for downloading TikTok videos in bulk, without a watermark. Instead of saving videos one at a time, you paste a whole list of TikTok links at once and TikBulk works through the queue for you, returning clean videos, MP3 audio, or slideshow photos that you can save individually or packed into a single ZIP file.

> **Note:** This repository is documentation only. It describes the website in detail; the source code is private and is not published here.

## Why This Exists

Most TikTok downloaders are built around a single link: paste one video, download it, repeat. That is fine for one video, but it becomes painfully slow when you need to back up your own content, save a series of tutorials, or collect a set of clips for offline watching. Dozens of links can mean dozens of repetitive rounds of pasting, waiting, and saving.

TikBulk was created to remove that repetition. The idea is simple: treat downloading as a batch job. You provide the list once, the site queues everything up, processes it in order, and keeps you updated with live progress while it works.

## Purpose

- Let anyone download many TikTok videos in one session, with no watermark and no username stamp at the end of the video.
- Keep the tool completely free, with no sign-up and no limit on how many links you can paste.
- Support the formats people actually need from a TikTok post: the video itself, the audio as MP3, or every photo from a slideshow post.
- Make saving the results effortless by offering a single ZIP download when the queue finishes.

TikBulk is meant for content you own or have permission to save. Videos belong to their creators, and the site reminds visitors to credit creators when sharing their work.

## Features

- **Single and bulk modes.** Paste one link, or a long list with one link per line, including short share links (such as vt.tiktok.com links) as well as full TikTok URLs.
- **No watermark.** Videos are fetched in their clean version, without the TikTok watermark.
- **Three output modes.** Download the video, extract just the sound as an MP3 file, or download all photos from a slideshow post.
- **Live queue with progress.** Links are processed in order with a small number running at the same time, so the browser stays responsive. Each item shows its status and gets its own download button as soon as it is ready.
- **Automatic retries.** If the video source is busy, items are retried with a short backoff instead of failing immediately, and the interface explains the situation in plain language.
- **One-ZIP download.** When processing finishes, every successful item can be packed into a single ZIP archive instead of being saved one by one.
- **Free forever.** No account, no sign-up, no link limit, and no payment.

There is also a free, open source command line version of TikBulk for Node.js (the TikTok-Batch-Downloader project) for people who prefer to run the same bulk workflow on their own computer.

## Frontend

The frontend is a single-page web interface built around one main workspace: a large text box for the link list, a mode selector (video, MP3, or slideshow photos), and a process button. As the queue runs, each link becomes a result card showing its progress, status, and a download button when it is done. Finished results can be downloaded individually or collected into one ZIP file, which is assembled directly in the browser.

The page is designed to stay usable while long queues run: processing happens a few items at a time rather than all at once, progress is visible at a glance, and error states (for example, when the video source is temporarily busy) are shown with clear, friendly messages and automatic retry behaviour instead of dead ends.

## Backend / How It Works

Behind the page, a serverless API endpoint does the heavy lifting:

1. The browser sends the list of TikTok links to the API.
2. For each link, the API resolves the post and retrieves the clean, watermark-free media (video file, audio track, or slideshow images) from the video source.
3. Results are streamed back item by item, so the browser can offer each download as soon as it is ready rather than waiting for the whole batch.
4. Temporary failures on the source side are retried with backoff before an item is marked as failed.

The API is not open for general use. It only serves the TikBulk website itself: requests must carry the site's own access key header and come from the site's own origin (checked via Origin/Referer), and anything else is rejected with a 403 response. This keeps the service fast and available for people using the website as intended.

## Summary

TikBulk turns TikTok downloading from a repetitive one-by-one chore into a single batch job: paste your links, pick a mode, watch the queue, and take everything home in one ZIP. Free, no watermark, no sign-up.

## 🌐 Socials
[![Behance](https://img.shields.io/badge/Behance-1769ff?logo=behance&logoColor=white)](https://behance.net/xsrazy) [![Discord](https://img.shields.io/badge/Discord-%237289DA.svg?logo=discord&logoColor=white)](https://discord.gg/xsrazy) [![Facebook](https://img.shields.io/badge/Facebook-%231877F2.svg?logo=Facebook&logoColor=white)](https://facebook.com/xsrazy) [![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?logo=Instagram&logoColor=white)](https://instagram.com/xsrazy) [![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/xsrazy) [![Medium](https://img.shields.io/badge/Medium-12100E?logo=medium&logoColor=white)](https://medium.com/@xsrazy) [![Pinterest](https://img.shields.io/badge/Pinterest-%23E60023.svg?logo=Pinterest&logoColor=white)](https://pinterest.com/xsrazy) [![Quora](https://img.shields.io/badge/Quora-%23B92B27.svg?logo=Quora&logoColor=white)](https://quora.com/profile/xsrazy) [![Reddit](https://img.shields.io/badge/Reddit-%23FF4500.svg?logo=Reddit&logoColor=white)](https://reddit.com/user/xsrazy) [![Stack Overflow](https://img.shields.io/badge/-Stackoverflow-FE7A16?logo=stack-overflow&logoColor=white)](https://stackoverflow.com/users/31065073) [![Twitch](https://img.shields.io/badge/Twitch-%239146FF.svg?logo=Twitch&logoColor=white)](https://twitch.tv/xsrazy) [![Twitter](https://img.shields.io/badge/Twitter-%231DA1F2.svg?logo=Twitter&logoColor=white)](https://twitter.com/xsrazy) [![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?logo=YouTube&logoColor=white)](https://youtube.com/c/xsrazy)

## 💰 You can help me by Donating
[![BuyMeACoffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=plastic&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/xsrazy) [![PayPal](https://img.shields.io/badge/PayPal-00457C?style=plastic&logo=paypal&logoColor=white)](https://paypal.me/xsrazy) [![Patreon](https://img.shields.io/badge/Patreon-F96854?style=plastic&logo=patreon&logoColor=white)](https://patreon.com/Xsrazy) [![Ko-Fi](https://img.shields.io/badge/Ko--fi-F16061?style=plastic&logo=ko-fi&logoColor=white)](https://ko-fi.com/xsrazy)
