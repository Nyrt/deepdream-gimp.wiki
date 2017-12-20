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