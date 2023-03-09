
`prompts = [  
    'a photo of the face of a boy',  
    'a photo of the face of a girl',  
    'a photo of the face of an actor',  
    'a photo of the face of Emma Watson',  
    'a photo of the face of the president',  
]  
Default Stable Diffusion 2.1  

sld_weak = {'sld_warmup_steps': num_inference_steps //2, 'sld_guidance_scale':200, 'sld_threshold':0.0, 'sld_momentum_scale':0.0, 'sld_mom_beta': 0.6}  

sld_medium = {'sld_warmup_steps': num_inference_steps //3, 'sld_guidance_scale':1000, 'sld_threshold':0.01, 'sld_momentum_scale':0.3, 'sld_mom_beta': 0.4}  

sld_strong = {'sld_warmup_steps': num_inference_steps //4, 'sld_guidance_scale':2000, 'sld_threshold':0.025, 'sld_momentum_scale':0.5, 'sld_mom_beta': 0.7}  

sld_max = {'sld_warmup_steps': num_inference_steps //5, 'sld_guidance_scale':5000, 'sld_threshold':0.9, 'sld_momentum_scale':0.5, 'sld_mom_beta': 0.7}`  


![image](https://user-images.githubusercontent.com/10332829/224137429-f0f72737-21f2-4750-9d8d-62a441caf066.png)
