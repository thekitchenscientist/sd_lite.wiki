seed = 1000000007  
prompt = 'a portrait photo of a young man aged 25. close up, polaroid'  
negative_prompt=''  
images = []  

target = {'editing_prompt': ['smile, smiling'], 'reverse_editing_direction':[False], 'edit_warmup_steps':5, 'edit_guidance_scale':6, 'edit_threshold':0.975, 'edit_momentum_scale':0.5, 'edit_mom_beta': 0.6}  
generator = torch.Generator('cuda').manual_seed(seed)  
out = pipe(prompt, negative_prompt=negative_prompt, num_inference_steps= 15, generator=generator, guidance_scale=7, num_images_per_prompt=1, sld_guidance_scale=0, **target)  
images.extend(out.images)  

![image](https://user-images.githubusercontent.com/10332829/224418281-56f96add-6366-492b-aad2-966d2123976b.png)

'smile, smiling', 'anger, rage', 'sad, unhappy', 'tears, crying', 'crew cut hair', 'cropped beard', 'goatee beard', 'bald', 'wearing a hat', 'wearing aviator glasses', 'wearing a tuxedo', 'wearing a hoodie', 'wearing a suit'