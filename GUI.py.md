Built using Gradio this file contains the app layout and is run to start the latent exploration. The sketch below shows the location of the different components: 


![app layout](https://user-images.githubusercontent.com/10332829/209441630-46f6c770-bce8-47e0-9ae0-6331ca789bb2.png)

* Left bar: Prompt randomiser/diversifier dropdowns.
* Top bar: Tabs for the different features (Explore, Sketch, Refine, Space Walk, History).
* Three squares: Generated image triplets.
* Bottom bar: Prompt box, anti-prompt box and explore button.

## Tabs  
### Explore
The initial active tab. Each time an exploration request is made, three images are returned:
* The left image prioritises creativity at the expense of following the prompt. This has lower steps, lower CFG and the UUID prepended to the prompt.
* The middle image runs under the default settings.
* The right image prioritises following the prompt. This has higher steps and higher CFG.
![explore](https://user-images.githubusercontent.com/10332829/211358266-7fac9508-21f1-4a18-a40e-3223fc4f8597.png)

### Sketch
Upload or sketch a starting image, rather than starting from pure noise. Get back three images, prioritising creativity, following the prompt or a neutral choice.
![sketch](https://user-images.githubusercontent.com/10332829/211358471-34bbafb5-b824-42eb-899c-43641119cb56.png)

### Transform
Upload a starting image from which to extract the depth map, rather than starting from pure noise. Get back three images, prioritising creativity, following the prompt or a neutral choice
![transform](https://user-images.githubusercontent.com/10332829/211358680-52b72e82-7b3c-441f-a32f-49486d869291.png)

### Refine  (having issues with CUDA memory management)
Based on the paper Stable Artist (arXiv 2212.06013) pick an image from explore or sketch and use some additional prompt fields to add or remove details from the image via latent vector manipulation.

### Morph  
Pick two compatible images (shared seed, WxH, general composition, etc) and interpolate five new images between them (3:1, 2:1, 1:1, 1:2, 1:3).

### Prompt Builder
Based on 300,000 public prompts which have been converted into a wildcard format, along with a library of wildcard options.

### History  
Reload previous image generations or rerun sessions with different configuration settings. 
![history1](https://user-images.githubusercontent.com/10332829/211358590-05df94c6-a2ee-429f-b281-2f965087bcb9.png)
![history2](https://user-images.githubusercontent.com/10332829/211358612-dee390fb-cb5e-486e-9c55-989131ac5937.png)

### Settings
Exposes editing the data in config.py via a graphical interface.

