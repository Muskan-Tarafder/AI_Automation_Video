# AI_Automation_Video


Project: Automated Educational Video Generation using n8n

This project uses an n8n workflow to automatically generate narrated educational videos from text prompts.

Workflow Overview:

1. GPT scene generation → creates title, narration, scenes JSON
2. Image generation → creates visuals per scene
3. Video generation → converts each image into scene video
4. Text-to-speech → generates narration audio
5. Video merge → combines scene videos
6. Audio overlay → adds narration to final video

Main File:
Working.json — complete n8n workflow export

How to Use:

1. Import Working.json into n8n
2. Add your API keys in the HTTP nodes
3. Run workflow

Output:
Final merged narrated video (MP4)

Author: Muskan Tarafder
