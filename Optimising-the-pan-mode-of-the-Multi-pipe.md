Around 700 images were generated to produce images of various

The default described in the paper was steps=50, guidance scale=7, window size=64, stride=8. For a 512x3072 panorama (64x384 latent) this would require 48 passes over the image per

700 seconds 1024x4096 64, 8

Turning the guidance down to 4 or 5 allows the number of steps to be reduced to 10 for most well known subjects. stride 16 is double 24. stride 8 is triple 16 (six times stride 24).



15 seconds 1024x1024 64, 24
90 seconds 1024x2048 64, 16
150 seconds 1024x3072 64, 16
90 seconds 1024x4096 64, 24
80 seconds 1536x2048 64, 24

Heights above 1024 don't work well.
112 seconds 2048x2048 56, 24 - technique starts to breaks down. Can't keep the separate parts of the image together
70 seconds 1536x2048 56, 24 - technique starts to break down. Can't keep the separate parts of the image together
With 768x768 model the upper limit is likely to be heights of 2304