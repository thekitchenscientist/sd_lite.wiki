The default settings for running the Latent Exploration. The idea is to abstract away all choices but the words used to summon forth images.

SPLIT_ATTENTION= True   
MEMORY_EFFICIENT_ATTENTION = True  
MODEL_ID = 'stabilityai/stable-diffusion-2-1-base'  
IMAGE_INPUT = '.\inputs'  
IMAGE_OUTPUT = '.\outputs'
IMAGE_FORMAT = 'PNG' # 'JPG'
IMAGE_SAMPLER = ''  
IMAGE_WIDTH = 512   
IMAGE_HEIGHT = 512    
IMAGE_SEED = 1000000007  
IMAGE_CFG = 7.5  
IMAGE_STEPS = 20  
IMAGE_CFG_OFFSET = 4  
IMAGE_STEPS_OFFSET = 5  