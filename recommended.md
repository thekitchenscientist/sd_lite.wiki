Image2Image is the real feature of SD that gives the best results. Text2Image is useful to generate new ideas, but can require 100's of generations to give enough usable parts to composite.  by artist FIRST LAST gives better results than just by FIRST LAST.

DDIM (general purpose): 10 steps to see what the seed will give. Euler A (faces): 16 steps to see what the seed will give.

Euler: CFG 7-9 25 Steps

DDIM, Euler, LMS, Heun, DPM2, LMS Karras, DMP2 Karras, LMS Larras, DPM++ 2M, DPM++ 2M Karras: 15-20 steps all resolve same result, sometimes needs 60 steps (CFG 12)
DDIM: 10 & 20 s teps image can be different
PLMS: poorly resolved at lower steps counts

Euler a, DPM++ 2S a, DPM2 a, DPM++ 2S a Karras, DPM2 a Karras, : 20-40 steps resolve similar images, CFG 7
DPM adaptive ignores steps and is based purely on CFG

DPM++ SDE, DPM++ SDE Karras:

DPM Fast:

DDIM and PLMS are slightly slower than the other samplers. Karras samples may give more detail in artistic images (12 steps, 7 CFG)

Optimum strategy: DDIM save at 10 and 20 steps (give choice after seeing images to go for another 10 steps), Euler a/DPM++ 2S a Karras save at (10) 20, 30 (give choice after seeing images to go for another 10 steps).

More steps with higher CFG to avoid overbaking, avoid too many steps with low CFG.

Delay inclusion of the end of the prompts containing artist names/styles until after step 2-4 (of 20), so that the composition is based on the prompt content not the styling.

SD 2.1 requires customising the negative prompt to match the art style rather than using a generic one for all images.

Artistic styles ned less steps than photographic before they start looking overbaked.

**References:**  
https://www.reddit.com/r/StableDiffusion/comments/yc4r43/helpful_xy_plots_i_created_to_visualize_parameter/
https://www.reddit.com/r/StableDiffusion/comments/xpup4j/xy_samplers_and_steps_faces_objects_landscape/
https://www.reddit.com/r/StableDiffusion/comments/yqs7pz/xy_plot_of_sampler_and_cfg_scale_for_my_quilling/
https://www.reddit.com/r/StableDiffusion/comments/zmd7pg/a_study_on_cfg_and_steps_with_euler_a_a_494_image/
https://www.reddit.com/r/StableDiffusion/comments/zwulvp/a_chart_of_each_sampler_by_output_image_with_the/

https://www.reddit.com/r/StableDiffusion/comments/zgk4qm/comparing_of_the_effect_of_samplers_and_negative/
https://www.reddit.com/r/StableDiffusion/comments/z7x32l/the_power_of_prompt_delay_of_artists_in_20/