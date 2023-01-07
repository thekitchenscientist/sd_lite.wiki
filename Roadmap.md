This page covers the feature options for SD Lite. It will give you a good idea of what the project priorities are, and what code is actively being worked on. 

## Completed  
Get SD 2.1 running with minimum dependencies on 7 year old CPU with 8GB RAM (RTX 2060 6GB VRAM)   
Minimalist GUI (prompt box, anti-prompt box and returned images only)  
Bracketing of steps and CFG  
Command Line Option to parse a text file with optional configuration choice  
Save image generation setting to PNG file  
Choice of Denoising Schedulers  
SQL lite database of prompt history  
Image to Image  
Depth to Image 
Safer Images (arXiv 2211.05105)  

## In Development  
Library of public prompts   
Output second image for each prompt at half the chosen step count  
Prompt builder based on data analysis of image aesthetics  
Development documentation  

## Planned  
Delay application of styling part of prompt  
Match Scheduler and anti-prompts to image style (e.g. Euler A for photographic)  
Better X-Y plots that maximise exploration of potential 113+ billion variants for each prompt   
Stable Artist (arXiv 2212.06013)  
Latent Walk  
Embeddings support  
Live count of Tokens used in prompt  
Prompt word sweeping ($age $gender $occupation $ethnicity $style)  
Noising/image variants

## Future Opportunities
Low VRAM settings  
4x Upscaler  
Aesthetic gradients  
Multiple simultaneous prompts
OpenAI Whisper for Speech2Image (improved accessibility)
Seamless textures  
Inpainting  
txt2mask/CLIP masking  
Renormalisation (reduce chance of overbaking images)  
Prompt simplifier  
Weighting of words in prompt  
LORA (if the quality improves enough)


## Discounted
BLIP/Image interrogation (doesn't work as well as people think)
NSFW image creation capability (trying to minimise bias)  
Face Fixing GANs (too many dependencies)  
Upscaling RealESRGAN (too many dependencies)  
Aesthetic ranking (too many dependencies)  
Dreambooth (too high VRAM requirements)
Hypernetworks  
CLIP guidance (too slow)
Extending accepted token count beyond 75  
Outpainting  
