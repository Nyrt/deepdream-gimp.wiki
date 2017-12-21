## Overview
**Laser Lemon** is a machine learning-based tool for artists. It is built off of the Google Deepdream engine, which "hallucinates" upon images by maximizing or minimizing features found within the image that correlate to a given class. This will, of course, be explained in much more detail in the relevant sections.

## Motivation & Goals

Deep learning algorithms have artistic applications that are inaccessible to people without a significant amount of domain knowledge. 

Our benchmarks for success are:
1. Wide range of creative control
2. Intuitive interface
3. Easy integration into existing workflow

## Non Goals



## Scenarios

As with most specifications, it is helpful to see some real-world examples of how this product would be used by people. We offer two scenarios.

**Scenario 1: Chris**
Chris is an artist who has hit a bit of a creative lull. He's been trying to come up with ideas for new pieces, but every time he starts one, he feels it's just the "same old, same old." He's read about recent advances in the technological side of art, such as generative artwork, but he's been intimidated by the learning curve. 

## Frontend
The frontend will be a Gimp plugin which will allow the user to integrate the algorithm into their existing workflow or software artists are likely to be familiar with. The interface will include:
* A preview window showing a low resolution version of the final effect, for tuning parameters
* A set of controls for choosing which specific features to maximize
* Controls for the degree/power of the effect 
* A menu for loading (and saving) presets
* Ability to mask out parts of the image (part of the Gimp plugin interface)
* Stretch goal: interface for selecting from multiple different networks.


## Backend
The algorithm itself is implemented in Tensorflow, which will be running in python executed by the frontend plugin.

During one iteration of the Deep Dream algorithm, the gradient of the input image with respect to the target features (typically calculated to maximize the selected features) are calculated and added to the image, multiplied by a "step size." This is repeated many times, resulting in a feedback effect which gradually accentuates the specific features wherever they appear in the image. 

As runtime is a strong concern, our implementation has a few tricks which help it run more efficiently. The input image is scaled down based on a predefined number of "octaves" and iteratively scaled up throughout the algorithm. This helps in two ways-- first, the algorithm is much faster on smaller images, and second, it helps create more large-scale structure, as the algorithm is applied at multiple scales, resulting in more cohesive images. 
The second major modification made is intended to solve the problem that the neural network only works with fixed size of images. The input image is cut into a grid with a random offset and the effect is applied iteratively across the tiles. The offset is randomized between each iteration, however, which prevents visible seams from appearing in the final image.

Masking will be performed by accepting the mask as a greyscale bitmap alongside the image and multiplying the gradients by the values in the mask at that location when they are applied. 

Stretch goal:

As Tensorflow has a standardized method for saving neural network architectures and weights, and functions exist for automatically computing gradients independent of architecture, it should be possible to make the algorithm modular enough that we can substitute in (somewhat) arbitrary neural network checkpoints, allowing an even broader degree of control and customizability to the user. 
