
[A recent paper described](https://arxiv.org/abs/2209.11711) how a genetic algorithm combined with crowd sourced image rating was used to assess which of the popular words from the SD 1.4 beta contributed to making more aesthetically pleasing images. Only 50 image pairs were evaluated and there were flaws in how the prompts were chosen and selection of the most common words. 

An [image aesthetics ranking algorithm](https://github.com/crowsonkb/simulacra-aesthetic-models) has been developed especially for synthetic images. When this was applied to the images used in the above study the results agreed with the crowdsourcing 75 % of the time. The differences were largely where one image aligned less well with the written prompt subject. Although the participants had been asked to only consider the aesthetics of the images, the text used to describe the prompt subject (but not the modifier words being tested) was visible on each page. In some cases, the images appear to have been chosen based on how well it aligned with that text rather than the aesthetics.

Since the public release of Stable Diffusion, thousands of image pair captions have been available to view on public discord servers, Reddit.com and various image generation services. I collected 1000 images from each of the communities below (where available) and ran them through the [Simulacra Aesthetic Model](https://github.com/crowsonkb/simulacra-aesthetic-models). The images from all the locations were combined and randomised before assessing the aesthetics in groups of 1000 images. Good refers to a score greater than 6.5 whilst bad was a score less than 4.5.

The Midjourney V4 channel was used as the benchmark for comparison against.



![image9](https://user-images.githubusercontent.com/10332829/210153946-2da4300e-723c-4e0e-990b-9cbeaa02273c.png)
