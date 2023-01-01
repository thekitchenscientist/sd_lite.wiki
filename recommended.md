Euler: CFG 7-9 25 Steps

DDIM, Euler, LMS, Heun, DPM2, LMS Karras, DMP2 Karras, DPM++ 2M: 15-20 steps all resolve same result, sometimes needs 60 steps (CFG 12)
DDIM: 10 & 20 s teps image can be different
PLMS: poorly resolved at lower steps counts
DPM adaptive ignores steps and is based purely on CFG

Euler a, DPM2 a,  DPM2 a Karras, DPM++ 2S a,: 20-40 steps resolve similar images, CFG 7

DPM++, DPM++ SDE, DPM++ 2S a Karras, DPM++ 2M Karras

Optimum strategy: DDIM save at 10 and 20 steps (give choice after seeing images to go for another 10 steps), Euler a/DPM++ 2S a Karras save at (10) 20, 30 (give choice after seeing images to go for another 10 steps).

More steps with higher CFG to avoid overbaking, avoid too many steps with low CFG.

Delay inclusion of the end of the prompts containing artist names/styles until after step 2-4 (of 20), so that the composition is based on the prompt content not the styling.

**References:**  
https://www.reddit.com/r/StableDiffusion/comments/yc4r43/helpful_xy_plots_i_created_to_visualize_parameter/
https://www.reddit.com/r/StableDiffusion/comments/xpup4j/xy_samplers_and_steps_faces_objects_landscape/
https://www.reddit.com/r/StableDiffusion/comments/yqs7pz/xy_plot_of_sampler_and_cfg_scale_for_my_quilling/
https://www.reddit.com/r/StableDiffusion/comments/zmd7pg/a_study_on_cfg_and_steps_with_euler_a_a_494_image/

https://www.reddit.com/r/StableDiffusion/comments/z7x32l/the_power_of_prompt_delay_of_artists_in_20/