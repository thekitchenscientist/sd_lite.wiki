Built using Gradio this file contains the app layout and is run to start the latent exploration. The sketch below shows the location of the different components: 

![app layout](https://user-images.githubusercontent.com/10332829/209441630-46f6c770-bce8-47e0-9ae0-6331ca789bb2.png)

* Left bar: Prompt randomiser/diversifier dropdowns.
* Top bar: Tabs for the different features (Explore, Sketch, Refine, Space Walk, History).
* Three squares: Generated image triplets.
* Bottom bar: Prompt box, anti-prompt box and explore button.

## Prompt Randomiser  


## Tabs  
### Explore
The initial active tab. Each time an exploration request is made, three images are returned:
* The left image prioritises creativity at the expense of following the prompt. This has higher steps, lower CFG and the UUID appended to the prompt.
* The middle image runs under the default settings.
* The right image prioritises following the prompt. This has lower steps and higher CFG (might also want to use CLIP guidance).

### Sketch
Upload or sketch a starting image, rather than starting from pure noise. Get back three images, prioritising creativity, following the prompt or a neutral choise.
### Refine  
Based on the paper Stable Artist (arXiv 2212.06013) pick an image from explore or sketch and use some additional prompt fields to add or remove details from the image via latent vector manipulation.  
### Space Walk  
Pick two compatible images (shared seed, WxH, general composition, etc) and interpolate five new images between them (3:1, 2:1, 1:1, 1:2, 1:3).
### History  
Reload previous image generations or rerun sessions with configuration different settings. 


## Prompt Boxes  
