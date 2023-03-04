Since the requirements of Stable Diffusion 2.1 are python, the software has also been written in core python. It has been coded following the PEP8 style guide and can be run via GUI Jupyter Notebook or CLI.  

The list below outlines the components and includes links for further details:

* [config.py](https://github.com/thekitchenscientist/sd_lite/wiki/config.py) (all the user setting that can be hidden)
* [functions.py](https://github.com/thekitchenscientist/sd_lite/wiki/functions.py) (how images are created and saved)
* [GUI.py](https://github.com/thekitchenscientist/sd_lite/wiki/GUI.py) (how the app should be laid out)
* [CLI.py](https://github.com/thekitchenscientist/sd_lite/wiki/CLI.py) (bulk image creation/manipulation via command line)
* [prompt_builder.py](https://github.com/thekitchenscientist/sd_lite/wiki/prompt_builder.py) (all the code for creating and manipulating prompts, including the lists to populate the UI dropdowns)
* [history.db](https://github.com/thekitchenscientist/sd_lite/wiki/history.db) (a database of all the sessions and image generations)
* \input (a copy of images used instead of a seed and created sketches)  
* \output (default location where the images are saved)  
* \src (where the customised pipelines are stored)  
* \resources (files to use as canvas for Sketch, sample scripts)  
* \prompts (the folder containing prompt.txt and config.py for use with the CLI  
* \notebooks (example notebooks used for testing and demonstrating the functionality)  