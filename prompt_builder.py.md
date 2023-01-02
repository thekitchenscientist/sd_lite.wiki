The key success of the Latent Explorer will be if it can encourage users to go beyond the usual subject choices and truly venture into the latent space. The best way to facilitate this exploration is to make it as easy as possible to generate diverse, reliable prompts.  

A typical prompt describes a subject, adds some additional details about the image composition and finishes with styling options. Sometimes the art medium is mentioned first or straight after the subject. This is because the CLIP attention goes from left to right, putting the artist first could prevent the the image being based on the subject.

### Categories of image
portraits, landscapes, buildings, interiors, animals, vehicles, still life

### Subjects
Animals, famous landmarks and locations, vehicles, humanoids, actor/actress, pop culture, celebrities, politicians, musicians or movie/TV/literature characters. A blend of 2-3 people/concepts that are well represented in CLIP can be used to evoke a consistent character.

### Modifiers
age, gender, years

### Styling
artist names, art techniques, art mediums, art movements, genres. How does the label relate to a colour, emotion or mood?  

Not all tokens have equal strength, and some can be ambiguous (e.g. alien) but hard to overcome the dominant meaning. Currently CLIP cannot count, give good hands (can't count), associate colour with objects in a scene, keep multiple subjects with different descriptions from merging, place objects in relative positions, understand actions and relationships, poses or composition.  

Generally long prompts fail the user expectation (missing out details) but too short can give unusable results without intervention (like Midjourney and DALLE2). Since any combination of tokens will return an image, no prompt, random noise and jibberish will all result in an image.

### Wildcard examples
\_\_celebrity\_\_ as \_\_pop culture figure\_\_. \_\_artist name\_\_, \_\_art medium\_\_  
\_\_subject\_\_ doing \_\_action\_\_ (in a \_\_location\_\_). \_\_styling\_\_