# General description:
We will integrate two technologies: the HuggingFace library and the ChatGPT Large Language Model. The user will provide a textual prompt that describes the image they want to create. The ChatGPT Large Language Model will be used to enhance this prompt by adding a more thorough description of the desired image. This enriched prompt will be used as input to the pre-trained models for image generation, which are accessed through HuggingFace.

# Flow description:
![image](https://user-images.githubusercontent.com/63366871/232163916-bcae5e63-571b-4373-86e2-c8a5db21d509.png)

# Image Comparation:
![image](https://user-images.githubusercontent.com/63366871/232156172-317caccf-5d16-4eab-b2b1-eff5c2bd2a01.png)

# Models:
ControlNet
Link: [ControlNet](https://github.com/lllyasviel/ControlNet)
Example:
![image](https://user-images.githubusercontent.com/63366871/232167742-fa1a9661-f7c8-4ac9-a5ae-4f71c1ed4d74.png)

Also, for demo purposes we will include the use of Graddio to create an interfaces.