During August 2022 the Stable Diffusion Discord server hosted beta-testing, with the images produced licenced for public reuse. Approximately 2.5 million text prompts were submitted resulting in ~14 million images (for each prompt 4 variations were returned). This data was subsequently [downloaded in bulk and made available]( https://poloclub.github.io/diffusiondb). It can also be viewed and searched at websites such as DiffusionDB, Krea.ai and Lexica.art.

One million prompt examples were left after removing duplicates, prompts shorter than 10 tokens or longer than 75 tokens from the corpus of fourteen million prompt-image pairs. JMP Text Explorer was used to analyse this list of prompts and identified 137,707 words or phrases. Of these 2,500 contained emoji or non-english characters which failed to encode reliably. Only 34,190 terms appeared 13 or more times in the corpus.
The word cloud below highlights the most popular terms.

_Figure 1 - Word cloud based on one milllion prompts submitted to the Stable Diffusion beta on Discord during August 2022._
![image1](https://user-images.githubusercontent.com/10332829/210153581-b9272588-4274-4c59-ab84-90a02f077546.png)

_Figure 2 - Most popular words and phrases in the corpus._ 
![image2](https://user-images.githubusercontent.com/10332829/210153646-f5566ead-558f-42ed-8a1d-4f47fdf6bbeb.png)
![image3](https://user-images.githubusercontent.com/10332829/210153647-eb0a867f-684b-4866-ab22-0e062544f97a.png)

The image generation from these prompts occurred in public. Early on it was identified that naming certain artists (such as Greg Rutkowski or Alphonse Mucha) gave a very high probability of a coherent image. This has led this dataset to be very biased towards a very limited subset of the possible terms that give coherent images.  
As a tool for helping people to write better prompts, GPT-2 text models have been trained on a random selection of 80,000 prompts from this corpus. Given a starting suggestion it tries to autocomplete the prompt. This analysis demonstrates such a tool is likely to have limited usefulness due to the heavy bias present in the raw dataset. 

### Python Natural Language Tool Kit (nltk)
To further understand the prompt, they were processed using the natural language tool kit. This identifies the type of words (verb, noun, adjective, etc) used to compose the prompt. Figure 3 compares the frequency of the word use against typical written language. There is some evidence the prompts in this corpus contain a greater proportion of nouns and adjectives.  
The number of each nltk word type was tabulated for each prompt and analysed using Principal component analysis (PCA). [Carrying out an outlier analysis the Hotellings T2 measure could be used to identify those prompts that that were the most unusually grammatically](https://github.com/thekitchenscientist/sd_lite/wiki/most-least-typical).

_Figure 3 - Grey dots are expected frequency from Longman Grammar of Spoken and Written English for written academic text._
![image5](https://user-images.githubusercontent.com/10332829/210153756-fe1b673f-d57f-44c8-acaf-90f41529f9b2.png)

### Combined Text Explorer and nltk
Each prompt in the corpus now had 400 columns indicating the presence of the most common terms and 21 columns containing the number of terms of each nltk type. The results of PCA analysis can be seen in Figure 4. Prompts in the lower right quadrent are associated with terms related to digital painting such as artstation, artgerm, greg Rutkowski, artgerm and WLOP. Combined they account for over one third of the corpus (360,435 prompts).  

To reduce the influence caused by near-identical prompts and close edits, k-means clustering (k=10,000) was used to thin the data. The prompt closest to the centre of each cluster was used as the representative example (Figure 4).

_Figure 4 - 10,000 prompts. Red indicates the number 0 was present, crosses are prompts containing the 5 most common digital painting terms (artstation, artgerm, greg Rutkowski, artgerm and WLOP). These make up 50% of the 10,000 selected prompts._
![image7](https://user-images.githubusercontent.com/10332829/210153725-ada2e87f-c9dd-4381-98d7-fe5c93e56724.png)
