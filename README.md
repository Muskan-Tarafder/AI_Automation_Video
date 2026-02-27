# AI_Automation_Video

AI Short Video Generator – n8n Workflow

This project is an automated pipeline that generates short educational videos using AI.

Workflow Steps:

1. Generate viral topic ideas using Groq LLM
2. Generate structured script with scenes
3. Convert scenes into images using Leonardo AI
4. Animate images into short clips
5. Generate narration audio using ElevenLabs
6. Sync narration with each clip using Creatomate
7. Merge all scene videos into final video
8. Export final MP4

Main File:
Working.json – full n8n workflow

How to Run:

1. Import Working.json into n8n
2. Add API keys in HTTP nodes
3. Execute workflow

Output:
Automated narrated educational video

Author: Muskan Tarafder
