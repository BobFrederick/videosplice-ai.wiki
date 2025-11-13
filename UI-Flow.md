# Welcome to the videosplice-ai wiki! 
📢 This section still needs some love but it's mostly to briefly show how the UI flow is currently organized.

## Adding Videos to the Queue / Queue Page
Users add original videos and optionally a .vtt file to skip AI transcription. Currently videos are processed 1 at a time to avoid GPU conflicts.

<img width="1366" height="671" alt="Queue_Page (Medium)" src="https://github.com/user-attachments/assets/64cc6b58-7e0d-42f8-afda-4f0eca99c82c" />

## Configuring your LLM Model for Segmentation
You can use any Open Source models via Ollama or BYOM currently there is support for OpenAI and Anthropic APIs

<img width="1366" height="584" alt="Model Config (Medium)" src="https://github.com/user-attachments/assets/705f4899-e8eb-4d77-8cbc-1a0ea478317f" />

## Tweaking the system instructions / Settings Page
You can adjust the system instructions for your most common use case in the **Prompt** settings.

<img width="1366" height="571" alt="System_Prompt (Medium)" src="https://github.com/user-attachments/assets/2e52b09f-3d94-480a-a6aa-72155f7bb61d" />


## Viewing the Results / Project Page
After the processing is complete you can view the results ( you might have to reload the page ) This is the project view. You can edit/add/remove segments and optionally have the LLM re-generate them.

<img width="1229" height="768" alt="Project_Page (Medium)" src="https://github.com/user-attachments/assets/4d3ae550-bbd5-45ad-ac07-e3919e80baf8" />

## Export Results / Downloads Page
Finally after you're happy with the segments you can export them all which will give you both the segments split and the .vtt captions files. 

<img width="1326" height="768" alt="Downloads_Page (Medium)" src="https://github.com/user-attachments/assets/704286aa-db2f-4bf0-be2f-248404236778" />

