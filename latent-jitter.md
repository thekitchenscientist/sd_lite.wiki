## Final result from merging 3 variations taken from the same seed
![burj2tourist3combo](https://user-images.githubusercontent.com/10332829/227999885-e4a9b69e-5b8a-4984-ae35-84d68477e0d3.PNG)
![paris0tourist3combo](https://user-images.githubusercontent.com/10332829/227999907-6ffc1a1c-3eeb-4651-8ab4-443154643350.PNG)  
Step 2 image 3 + Step 3 image 3 and Step 2 images 1 + 3  

# The process

### 1. Explore prompts with seed where canvas is padded by 8 pixels to find a desirable composition
![98d3696c-8123-4406-add5-325a4ea1526a_0](https://user-images.githubusercontent.com/10332829/228000592-429aa4ce-6f69-4fdd-8392-b68f0ae66a45.PNG)

### 2. Request variants on that prompt/canvas size
![image](https://user-images.githubusercontent.com/10332829/227999849-6a8b57bf-f5c1-49d8-8543-7ff3c4fd9fd4.png)  
Use of sld (above) is desirable to give better results (below, without)
![image](https://user-images.githubusercontent.com/10332829/228000845-cffd91d1-481a-49d8-a0e2-e1705162a364.png)

### 3. Use SEGA to swap the landmark in the background.
![image](https://user-images.githubusercontent.com/10332829/228001349-23740e4a-4c72-45f4-8770-4d1c0293fa53.png)
Use sem_guidance without sld for best results (above), better than results than applying SEGA directly or with sld (below). This can be done by generating the images twice, first with SEGA using the command sem_guidance = pipe.sem_guidance to save the guidance to the pipe. This can be applied to the second image using sem_guidance = sem_guidance, in place of **target.
![image](https://user-images.githubusercontent.com/10332829/228002355-72c32cb1-0cbf-4565-af3e-ad4159522e7e.png)  

### 4. Sample code

num_images_per_prompt=1  
height=width=512  #set to 520 for initial image  
alt_mode_variants = 1  #set to 0 for initial image  
num_inference_steps = 15  
guidance_scale = 5  

target = {'editing_prompt': ['effiel tower','Burj Khalifa'], 'reverse_editing_direction':[True,False], 'edit_warmup_steps':3
      , 'edit_guidance_scale':5, 'edit_threshold':0.95, 'edit_momentum_scale':0.35, 'edit_mom_beta': 0.6}  
prompt = 'a beautiful woman in paris taking a selfie. detailed face, effiel tower in distance'  
alt_prompt = 'oil painting'  
alt_mode="0.25"  

generator = torch.Generator('cuda').manual_seed(1000000007)  
out = pipe(prompt, height=height, width=width, num_inference_steps=num_inference_steps, num_images_per_prompt=num_images_per_prompt, generator=generator, guidance_scale=guidance_scale, alt_mode=alt_mode, alt_prompt=alt_prompt, alt_mode_variants=alt_mode_variants,  
          **target,sld_guidance_scale=0)  
sem_guidance = pipe.sem_guidance

generator = torch.Generator('cuda').manual_seed(1000000007)  
out_final = pipe(prompt, height=height, width=width, num_inference_steps=num_inference_steps, num_images_per_prompt=num_images_per_prompt, generator=generator, guidance_scale=guidance_scale, alt_mode=alt_mode, alt_prompt=alt_prompt, alt_mode_variants=alt_mode_variants,  
          sem_guidance =sem_guidance,sld_guidance_scale=0)

