# Most popular words by role in prompt

Within a prompt, words are chosen with specific roles in mind. Some describe what should be in the image (subject, attributes, location), others set how the image should be laid out (composition, modifiers) and finally some describe the desired style (artist, medium, art movement).
The CLIP model is unidirectional and places more emphasis on tokens occurring at the start of the prompt. This typically means prompts follow the construct of what, how, style. Many tokens related to artist, medium and art movement can have a strong effect. The magnitude of this effect can be tuned by moving the style words from the end of the prompt towards the middle.

One million prompt examples were left after removing duplicates, prompts shorter than 10 tokens or longer than 75 tokens from the corpus of fourteen million prompt-image pairs generated during the SD 1.4 beta. JMP Text Explorer was used to analyse this list of prompts and identified 137,707 words or phrases. Of these 2,500 contained emoji or non-english characters which failed to encode reliably. Only 34,190 terms appeared 13 or more times in the corpus.

The top 25 terms for each of the different roles words might take in a prompt can be found below:

![image8](https://user-images.githubusercontent.com/10332829/210153471-26e1a7ec-6412-4e4c-9ce1-a493f9d9d204.png)
![image10](https://user-images.githubusercontent.com/10332829/210153448-528a4394-e568-4fae-aade-82f06dcee3fb.png)
![image11](https://user-images.githubusercontent.com/10332829/210153450-fbb8d38c-b5c7-4e2e-8860-e66a7ac733ca.png)
![image12](https://user-images.githubusercontent.com/10332829/210153452-ea1cd5da-5362-4afd-a76c-261127837823.png)
![image13](https://user-images.githubusercontent.com/10332829/210153453-583d82f2-8d95-47c1-bb89-b06638bbabed.png)
![image14](https://user-images.githubusercontent.com/10332829/210153455-e9d28c87-f926-4255-b7c4-119fa4178ef2.png)
![image15](https://user-images.githubusercontent.com/10332829/210153456-908fbf95-dfe1-434f-97a1-fbb12e773052.png)
![image16](https://user-images.githubusercontent.com/10332829/210153458-af0ca32a-0eb2-4aa8-96bc-84f42dc7dc37.png)
![image17](https://user-images.githubusercontent.com/10332829/210153459-f2dbe888-fd62-4276-8e67-d7ebaadc9076.png)
![image18](https://user-images.githubusercontent.com/10332829/210153460-719e2c05-b603-468f-a4e4-a1bac266ce0b.png)
![image19](https://user-images.githubusercontent.com/10332829/210153461-13f88790-4377-4209-a768-521878c9c0b2.png)
![image20](https://user-images.githubusercontent.com/10332829/210153462-ff4ac003-b46a-4ed4-8c6a-181c792f8832.png)
