# Stable Diffusion Image Generation

## Project Overview

This project demonstrates **AI Image Generation using Stable Diffusion 1.5**. It uses a text prompt to generate a new image with the help of a pre-trained Diffusion Model.

The project is implemented using Python and the Hugging Face Diffusers library in a Jupyter Notebook / Google Colab.

## Project Objective

To understand how Generative AI and Diffusion Models work by generating images from natural-language text prompts.

## Technologies Used

- Python
- PyTorch
- Hugging Face Diffusers
- Stable Diffusion 1.5
- Google Colab / Jupyter Notebook

## How It Works

The project follows these steps:

1. Import the required Python libraries.
2. Detect whether GPU (CUDA) or CPU is available.
3. Select the appropriate numerical precision.
4. Load the pre-trained Stable Diffusion 1.5 model.
5. Provide a text prompt describing the desired image.
6. Generate an image using the diffusion pipeline.
7. Save and display the generated image.

## Example Prompt

```python
prompt = "a cute girl playing at the beach, highly detailed"
```

## Generated Output

The generated image is saved as:

```text
beach_girl.png
```

## Installation

Install the required libraries:

```bash
pip install torch torchvision
pip install diffusers transformers accelerate safetensors
```

## How to Run

1. Clone or download this repository.
2. Open `Diffusion_model_using_stable_diffusion.ipynb` in Google Colab or Jupyter Notebook.
3. Install the required dependencies.
4. Select a GPU runtime if available.
5. Run the notebook cells in order.
6. Enter your preferred text prompt.
7. View and save the generated image.

## Hardware Requirements

- Python environment
- GPU with CUDA support recommended
- CPU can also be used, but image generation may take considerably longer.
- Sufficient RAM and GPU memory to load the model.

## Learning Outcomes

Through this project, I learned:

- Fundamentals of Generative AI.
- Introduction to Diffusion Models.
- Forward and Reverse Diffusion concepts.
- Loading pre-trained AI models using Hugging Face Diffusers.
- Selecting CPU and GPU devices using PyTorch.
- Generating images from text prompts.
- Saving and displaying AI-generated images.

## Project Structure

```text
Stable-Diffusion-Image-Generation/
│
├── Diffusion_model_using_stable_diffusion.ipynb
├── beach_girl.png
└── README.md
```

## Conclusion

This project provides practical experience with Stable Diffusion and demonstrates how text prompts can be transformed into AI-generated images using Generative AI.

