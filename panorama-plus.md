# Panorama Modes
The panorama modes work by scanning the diffusion head across the canvas rather than denoising the entire canvas in one go per step. As a result the DDIM scheduler is required, others produce black or grey images.  

## 1. Panorama versus a big image
Requesting a 1536x512 image directly or in panorama mode produces the same latent but they are denoised differently. The first image was denoised in one go. Notice the lack of details and repetitive structure.  
![72af0ab1-3ced-48db-a1d4-66ecf883bc4a_2](https://user-images.githubusercontent.com/10332829/228035360-e5b7f398-91e8-4cac-8b20-1de2394bf852.PNG)  
Below is a panorama with a scan step size of 128 pixels. The foreground is much more interesting.
![1762fa36-09a9-4c14-be64-0f4df9674929_2](https://user-images.githubusercontent.com/10332829/228035391-e47c33a0-eca9-466c-954a-39165ffcca12.PNG)  
Since they share the same overall features it can be interesting to combine elements of the two...  
![panorama_composite](https://user-images.githubusercontent.com/10332829/228040629-6514ba87-9c0a-4fed-8c33-d0266fd2a3be.PNG)

## 2. Vertoramas are also possible

## 1. How stack mode works
![bec17948-1a68-4741-b01c-094e81a72353_0](https://user-images.githubusercontent.com/10332829/226462222-1e368ecf-f4b8-430a-96d5-b11975489eb8.PNG)
![ff086ab3-7735-4943-8fe2-5d7293163659_0](https://user-images.githubusercontent.com/10332829/226462236-7f464fb7-8034-4a25-9291-ebf48017f613.PNG)


![418d963f-1385-446d-94c6-068dca369595_0](https://user-images.githubusercontent.com/10332829/226462166-68a20d8e-06b7-4b76-bd30-42f1a16158c7.PNG)