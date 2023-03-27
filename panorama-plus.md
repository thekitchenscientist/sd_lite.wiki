# Panorama Modes
The panorama modes work by scanning the diffusion head across the canvas rather than denoising the entire canvas in one go per step. As a result the DDIM scheduler is required, other schedulers produce black or grey images.  For simplicity the denoising area is fixed to a square.

## 1. Panorama versus a big image
Requesting a 1536x512 image directly or in panorama mode produces the same latent but they are denoised differently. The first image was denoised in one go. Notice the lack of details and repetitive structure.  
![72af0ab1-3ced-48db-a1d4-66ecf883bc4a_2](https://user-images.githubusercontent.com/10332829/228035360-e5b7f398-91e8-4cac-8b20-1de2394bf852.PNG)  
Below is a panorama with a scan step size of 128 pixels. The foreground is much more interesting.
![1762fa36-09a9-4c14-be64-0f4df9674929_2](https://user-images.githubusercontent.com/10332829/228035391-e47c33a0-eca9-466c-954a-39165ffcca12.PNG)  
Since they share the same overall features it can be interesting to combine elements of the two...  
![panorama_composite](https://user-images.githubusercontent.com/10332829/228040629-6514ba87-9c0a-4fed-8c33-d0266fd2a3be.PNG)

## 2. Vertoramas are also possible
![dc52ed0d-53bc-4ed9-b055-f7f6ffa8f9fb_0](https://user-images.githubusercontent.com/10332829/228041124-5982dbd7-3899-4b78-8f9a-876137ab0543.PNG)

## 3. Cross fade
Alternatively we can define a style prompt to the whole image and then give two subjects to fade between. The cross fade parameter allows for tuning of where the changeover occurs:
![image](https://user-images.githubusercontent.com/10332829/228042090-cf485f8e-3cbb-4d19-bb17-a38e67b35728.png)
crossfade = left [5, 10], middle 7 or right [10,5] of the image.

Dimensions in the short axis greater than the denoising window (typically 512 or 768) are possible but it increases image generation time greatly as only a 128x128 square is kept from every denoising window (rather than a 128x512 rectangle).

## 4. Stack mode
An alternative approach it to make the denoising window bigger than the scan size (e.g. 640x640). This allows the adjacent diffusions to mix but without requiring many additional steps. One downside is the temporal cohesion is limited to 2x2 grids, above this the different parts of the image drift apart in style.
![bec17948-1a68-4741-b01c-094e81a72353_0](https://user-images.githubusercontent.com/10332829/226462222-1e368ecf-f4b8-430a-96d5-b11975489eb8.PNG)
Diffusion window 640x640, scan size 512x512 (above). Diffusion window 512x512, scan size 512x512 (below) 
![ff086ab3-7735-4943-8fe2-5d7293163659_0](https://user-images.githubusercontent.com/10332829/226462236-7f464fb7-8034-4a25-9291-ebf48017f613.PNG)

By increasing the diffusion window size (640, 680, 720) we request a slightly different canvas size each time, resulting a desirable side effect of image to image variation with the same seed. Lower than a 640x640 denoising window, the adjacent squares don't blend well and above 720x720 generation artefacts start to occur. 
![image](https://user-images.githubusercontent.com/10332829/228043325-54ffad2a-91f4-4800-bf2b-045bccd25d94.png)

## 5. Latent Walk
A latent walk can be considered a special case of a panorama where the 512x512 noise is tiled and the text embedding is interpolated. It took relatively little extra code to incorporate into the pipe.  
![image](https://user-images.githubusercontent.com/10332829/228045595-05e20f26-28e3-4a1c-be9f-ccef617ae801.png)

## 6. Latent Jitter
If we pad the latent canvas when it is generated to give a 1x4x65x65 latent, it is possible to sample four different 1x4x64x64 latents from this by dropping one row on two adjacent sizes. They share almost all the same noise, so produce different but highly related images. This gives 4 opportunities with one seed to get parts of the image that will easily blend together. As with the stack mode, increasing the padding, alters the starting latent.  

![image](https://user-images.githubusercontent.com/10332829/228046561-0955240a-afc6-40e4-8f91-c8b15a30c445.png)


## 7. Code Examples
seed = 1000000007   
num_inference_steps=10   
guidance_scale = 5   
cross_fade = 7   
alt_mode_variants = 0   
extras={'alt_prompt':alt_prompt,'alt_mode':alt_mode,'pan_window_size':pan_window_size,'pan_stride':pan_stride,'cross_fade':cross_fade, 'alt_mode_variants':alt_mode_variants}   
generator = torch.Generator('cuda').manual_seed(seed)   
out = pipe(prompt=prompt, width=width, height=height, num_inference_steps=num_inference_steps, generator=generator, num_images_per_prompt=1, guidance_scale=guidance_scale, **extras)   

width=1536   
height=512   
prompt="唐古拉山, 水彩画"   
alt_prompt=None   
alt_mode="panorama"   
pan_window_size = 512   
pan_stride = 128 #can be as low as 64 or high as 192   

width=512   
height=1024   
prompt="黄果树瀑布"   
alt_prompt=None   
alt_mode="vertorama"   
pan_window_size = 512   
pan_stride = 128 #can be as low as 64 or high as 192   

cross_fade = [5, 10] #can be a single number from 20 to 2 or a pair of numbers as a list   
width=2048   
height=512   
prompt = "拍摄"   
alt_prompt = ["太行山","瀑布群"] #needs to be two items in the list   
alt_mode="crossfade"   
pan_window_size = 512   
pan_stride = 128 #can be as low as 64 or high as 192   



width=512   
height=512   
prompt = "雷雨, 唯美插画"   
alt_prompt = `[["太行山","太行山"],["瀑布群","灌木丛"]]` #the dimensions of this list determine the dimensions of the image   
alt_mode="stack"   
pan_window_size = 640 #in range 640 to 720 multiples of 8   
pan_stride = 512   


width=512   
height=512   
prompt = "一棵树水彩画"   
alt_prompt = ["春天","夏天","秋天","冬天"] #this is the list of prompts (combined with the overall prompt) to step between   
alt_mode="walk 1" #the number after walk determines the number of intermediate images between prompts   
pan_window_size = 512   
pan_stride = 512   


prompt = "一棵树水彩画, 秋天"   
alt_prompt = None   
alt_mode="variants"   
alt_mode_variants = 1    
height=width=pan_window_size=pan_stride = 512    