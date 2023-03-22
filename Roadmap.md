This page covers the feature options for SD Lite. It will give you a good idea of what the project priorities are, and what code is actively being worked on. 

## Completed  
Get SD 2.1 running with minimum dependencies on 7 year old CPU with 8GB RAM (RTX 2060 6GB VRAM)   
Minimalist GUI (prompt box, anti-prompt box and returned images only)  
Bracketing of strength, steps and CFG  
Command Line Option to parse a text file with optional configuration choice  
Save image generation setting to PNG file  
Choice of Denoising Schedulers  
SQL lite database of prompt history  
Image to Image  
Depth to Image 
Safer Images (arXiv 2211.05105)  
Blank single colour PNG files to use as a canvas for sketch
Delay application of styling part of prompt (until after n_step*0.15), to allow composition to form without being confused by styling text (artists behave as in SD 1.5 with this approach)
Noising/image variants - provide two prompts to be weighted, switched, delayed or transitioned between (access images not possible with Explore).   
Funhouse - flip/rotate latents at 25-75% of way through denoising for strange effects   
Applied Safe Latent Diffusion to img2img pipe  
Morph - Latent Walk in 5-60 steps between two prompts (DDIM only) 
Renormalisation (reduce chance of overbaking images)  
Pan -  Implementation of MultiDiffusion/Mixture of Diffusers with added ability to create images of any size regardless of VRAM (DDIM only)  
Better VRAM model management - moves previously loaded models to CPU but now only two pipes.   

## In Development  
Low VRAM settings  
Hybrid - Multiple simultaneous prompts or only applied to part of the image   
Refine - Stable Artist (arXiv 2212.06013) - tried once but got mis-matching tensor formatting issues  
Library of public prompts converted to wildcard format (>250,000)  
Prompt builder (informed by data analysis of prompt grammar, toxicity, image NSFW ratings & image aesthetics)  


## Fixes/Improvements/Considerations
Save date of prompt to database (date->string & string->date functions)  
Live count of Tokens used in prompt  
Apply Safe Latent Diffusion to depth2img pipe (having issues with how the depth mask alters the latents)  

## Planned/Desired  
CLI support for img2img and depth2img (Image URL | prompt | anti-prompt per line in text file)  
Setting Tab to allow editing of config.py via GUI? (although it goes against the simple principle)  
Easy way to trigger single seed per session without editing config.py?  
Editable tables in History?  
Embeddings support  
Better X-Y plots that maximise exploration of potential 113+ billion variants for each prompt   
Prompt word sweeping ($age $gender $occupation $ethnicity $style)  
Replay session prompts with different base settings (seed, scale, strength, offset, sampler)

## Future Opportunities
Aesthetic gradients  
OpenAI Whisper for Speech2Image (improved accessibility)  
Seamless textures  
4x Upscaler  
Match Scheduler and anti-prompts to image style (e.g. Euler A for artistic, Karras 2M++ SDE for photographic, UniPC for low VRAM)  
Prompt simplifier  
LEAP TI  
LEAP LORA (if the quality/speed improves enough)   
txt2mask/CLIP masking  
256x256 SD2.1 model with lazy upscale for faster ideation/exploration
On load show 5 different images generated via randomly chosen gradient aesthetics, prompt methods, and subjects from a person interest list
Navigate/show the images in a graph format to see the relationships. 

## Discounted
Edit - InstructPix2Pix (extra model to load and manage)
Weighting of words in prompt (doesn't make for simple prompts)
BLIP/Image interrogation (doesn't work as well as people think) - use PEZ as separate tool, requires 6 GB VRAM?
NSFW image creation capability (trying to minimise bias)  
Face Fixing GANs (too many dependencies)  
Upscaling RealESRGAN (too many dependencies)  
Aesthetic ranking (too many dependencies)  
Dreambooth (too high VRAM requirements)
Hypernetworks  
CLIP guidance (too slow)
Extending accepted token count beyond 75  
Outpainting  
Inpainting   
