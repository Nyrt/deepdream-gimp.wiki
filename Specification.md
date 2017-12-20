## Motivation & Goals

Deep learning algorithms have artistic applications that are inaccessible to people without a significant amount of domain knowledge. 

Our benchmarks for success are:
1. Wide range of creative control
2. Intuitive interface
3. Easy integration into existing workflow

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
During one iteration of the Deep Dream algorithm, the gradient of the input image with respect to the target features (typically calculated to maximize the selected features) are calculated and added to the image, multiplied by a "step size." This is repeated many times, resulting in a feedback effect which gradually accentuates the specific features wherever they appear in the image. As runtime is a strong concern, our implementation has a few tricks which help it run more efficiently. The input image is scaled down based on a predefined number of "octaves" and iteratively scaled up throughout the algorithm. This helps in two ways-- first, the algorithm is much faster on smaller images, and second, it helps create more large-scale structure, as the algorithm is applied at multiple scales, resulting in more cohesive images. 
The second major modification made is intended to solve the problem that the neural network only works with fixed size of images. The input image is cut into a grid with a random offset and the effect is applied iteratively across the tiles. The offset is randomized between each iteration, however, which prevents visible seams from appearing in the final image.
