# Trigger tests

For each skill: three requests that should load it and two similar ones that should not. Run them against all the descriptions before changing any `description`.

| Skill | Should load | Should not load |
| --- | --- | --- |
| `video-transcripts` | "Summarize this for me: https://youtu.be/jNQXAC9IVRw" · "I need an SRT of this Reel: https://www.instagram.com/reel/Df3Rp0bKNdr/" · "Get the transcripts of these 12 TikToks so I can search them" | "Transcribe this mp3 from my laptop" · "Download this YouTube video as mp4" |
| `video-download` | "Save this TikTok as an MP4: https://www.tiktok.com/@scout2015/video/6718335390845095173" · "I only need the audio of this YouTube video as MP3" · "Download seconds 10 to 25 of this X video" | "What is said in this video? I just need the text" · "Compress this mp4 on my disk to 10 MB" |
| `ai-answer-visibility` | "Does ChatGPT mention HubSpot when asked for the best CRM?" · "Check if Claude and Perplexity recommend our brand acme.com for 'best project management tool'" · "Which competitors show up in AI answers for our category?" | "Write SEO blog posts so we rank on Google" · "What are people on Reddit saying about our brand?" |
| `page-history` | "What did https://apify.com/pricing say in 2024?" · "When did this competitor change its terms of service page?" · "Recover the text of this deleted blog post from the archives" | "Monitor this page and alert me when it changes from now on" · "Download this YouTube video" |
| `nsfw-image-detector` | "Check these 200 user-uploaded image URLs for nudity and violence" · "Flag which of these profile photos are unsafe to publish" · "Tag these product images by category and content" | "Generate an image of a cat" · "Remove the background from this photo" |
