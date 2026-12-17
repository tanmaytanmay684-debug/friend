# Friend

Friend is an AI chat website created by **Tanmay Kumar**.

## Features
- Chat with an AI assistant
- Upload photos and text files
- Draw simple pictures and logos (download as SVG or PNG)
- Voice input (in supported browsers)
- Chat styles: Study Helper, Coding Buddy, Writing Coach, Funny Friend, Translator
- Dark and light theme
- Rename chats and save them as text files

## How it works
The website (`index.html`) sends your messages to a small Cloudflare Worker. The Worker keeps the secret AI key safe and talks to the Gemini API.

## Notes
- This is a free project, so it may stop answering if the free limit is reached. Try again later.
- Please do not share private or personal information in the chat.
