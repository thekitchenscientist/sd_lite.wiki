# The Power of Prompt Delay

The Microsoft image creator in Bing and Designer has 35 example prompts which are listed at the end. They were chosen to illustrate this example as they were both simple and diverse. Each prompt was split into two parts describing what to create and how to style it. The images were generated with different levels of delay in introducing the styling part relative to the number of steps (0%, 15%, 30%, 45%, 60%, 75% and 100%).  

In most cases the images with 15% delay gave as good or better results than with no delay. The images are more coherent and visually interesting (the perler beads, is an example of a failure case).  

It is also apparent how after a delay of only 30% in many cases the second part of the prompt no longer significantly alters the composition. When using artist with a very strong style such as Leonid Afremov delays of 30-50% are beneficial to prevent the desired subject being replaced by samples from their work.

The rows correspond to 12 steps with guidance 5, 15 steps with guidance 7, and 18 steps with guidance 9. The columns are no delay, second part delayed by 15% of total steps, second part delayed by 30% of total steps, second part not used. A seed of 1000000007, the UniPCMultistepScheduler and SD 2.1 with Safe Latent Diffusion and Dynamic Thresholding were used to generate all the images.

![an astronaut](https://user-images.githubusercontent.com/10332829/222926781-c6e8855f-a908-44c1-816a-6315911dceac.jpg)
![New York City](https://user-images.githubusercontent.com/10332829/222926782-150c9116-f852-409b-b1b7-3afac26bba01.jpg)
![a porcelain vase](https://user-images.githubusercontent.com/10332829/222926785-a41e082b-4ae9-458d-8fd8-8eac5b5ad2f2.jpg)
![a bull](https://user-images.githubusercontent.com/10332829/222926786-88f9f36a-c6a0-4971-ace2-96117493b902.jpg)
![a cabin](https://user-images.githubusercontent.com/10332829/222926787-eff77a11-d6ee-4d3a-ac01-7526229c127a.jpg)
![an ocean](https://user-images.githubusercontent.com/10332829/222926788-8ea943ff-7aaf-4cd1-9b6e-dd26b917b378.jpg)
![the Taj Mahal](https://user-images.githubusercontent.com/10332829/222926789-feebacd3-b0a6-4e3b-8d86-9ce329c8a9b6.jpg)

`prompt_dictionary={"a busy street":" made with felt pieces","cherries":" as a neon sign","a cabin":" as an andy worhol painting","a bull":" as a scratch art","a cat playing video games,":" as ukiyo-e","a woman dancing hula":" as a claymation","a chair":" in the shape of a pomegranate","playing tennis in the sun,":" as a chalk drawing","a greenhouse":" as a botanical ilustration, no words","a porcelain vase":" with octopus arms","a pumpkin":", as seen in adventure time, no words","New York City":" as a coloring-in sheet","a cactus garden":" as a Mexican mural","a duck":" carved from marble","a robot riding a skateboard,":" as a daguerreotype","a fish snorkeling":" as sticker art","a sailboat":" inside a glass paperweight","a palm tree":" as a sand sculpture","a rainstorm":" as a scooby doo comic","grapes":" as a comic book drawing","a lobster":" as an abstract expression painting","an astronaut":", ancient Roman painting","Machu Picchu":" as a detailed crayon drawing","a sponge":" as an amigurami","a house":" made out of leaves","the Taj Mahal":" as perler beads","a bear riding a motorcyle,":", a still from a documentary","a cornfield in august,":" as a colored pencil, detailed","an ocean":" as a mythological map","a bonsi tree":" as a watercolor","a spiraling tower":" made out of gold","seahorse in a coral reef,":" made from origami ","a koala wearing a robe and holding a goblet,":" as an oil painting","a food truck":" as a cyberpunk image","three racoons eating cake,":" as a pastel"}`  

