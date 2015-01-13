This page describes all of the options in chromaria-params.txt. Configuring these options will allow you to run a variety of experiments without having to recompile the source code. 

**Do not use Notepad to open the parameters file.** The file may display incorrectly.

# Parameters File Format
The parameters file is split into sections roughly according to run mode / functionality. 

Some parameters have binary values and are preceded by a '[x]'.  **When checking these boxes, make sure to use a lowercase x and remove any extra whitespace.**  Similarly, when unchecking a box, make sure to leave a space where the x  was previously.

## Run Mode
Choose exactly **one** of the following options:

* New novelty search - see [Running Novelty Search](https://github.com/lsoros/chromaria/wiki/Running-Novelty-Search)
* New evolution run - see [Running Open Evolution](https://github.com/lsoros/chromaria/wiki/Running-Open-Evolution)
* Replay existing run - see [Replaying Open Evolution](https://github.com/lsoros/chromaria/wiki/Replaying-Open-Evolution)
* Replay one individual - see [Replaying One Individual](https://github.com/lsoros/chromaria/wiki/Replaying-One-Individual)
* Debug mode (keyboard control)


## Novelty Search
* Bidirectional trials - if this box is checked, individuals must pass two trials starting with different initial headings to be considered successful. Otherwise they only have to succeed on one trial.
* Freeze individuals after they attempt to plant - if this box is checked, individuals are only allowed one planting attempt. Otherwise they are allowed to keep trying to plant even after a failed attempt.
* Stop novelty after <1000> individuals have been evaluated - if this box is checked, novelty search will run for the amount of time indicated (the value inside the <> can be changed to any positive integer). Otherwise it will run infinitely. 

* Behavior vector update interval - see the [Novelty Search Users Page](http://eplex.cs.ucf.edu/noveltysearch/userspage/#howtoimplement). This number may be lowered to increase performance with the tradeoff that the vector will be less informative.
* Population size - traditional EA population size
* Archive threshold - see the [Novelty Search Users Page](http://eplex.cs.ucf.edu/noveltysearch/userspage/#howtoimplement)

## Behavior Vector Weights
By default, the three behavior components are given equal weight (1.0) for distance calculations. However, the weights can be changed to make differences on some components more significant than on others. 

## Initial Seed
File paths for the initial seed components. Paths are relative to the Genomes folder, which is the root folder for all CPPNs. 

## Main Loop Options
The binary options in this section are controls for testing the hypotheses presented in [the original Chromaria paper](http://eplex.cs.ucf.edu/publications/2014/chromaria-alife14). 

* Control 1: everyone can plant
* Control 2: creatures can't see each other

Controls 3 and 4 have yet to be implemented.

* Name of folder containing run logs and morphologies - Chromaria dumps the genome of every individual it finds, along with parent queue and planting attempt information. 
* Max parent list size - number of individuals that can actively reproduce. 
* Max number of genomes generated - defines an ending point for the simulation for the sake of consistent experimental setups.
* Minimum creature size - an integer between 0 and 100. If this value is set too low, individuals may become so small that they are not easy to see with the human eye.

## Replay Options
* Snapshot folder number: indicates at which time point to begin when [Replaying Open Evolution](https://github.com/lsoros/chromaria/wiki/Replaying-Open-Evolution)

## General World Configuration
Choose exactly **one** of the following two options:
* Background generated based on seed morphology
* Grey striped background - useful for debugging

Initial world height and width should be adjusted to suit your screen. Be careful about these parameters when replaying runs on different machines.

* Color all 4 borders of the world - if this box is checked, the colored border will completely surround the world. Otherwise, only the topmost edge will have a colored border.
* Color ratio - determines the thickness of the colored border, which is a percentage of the total region height. 
* Max time steps - maximum lifespan for one individual


## CPPN Activation Function Selection Probabilities
Parameters for [HyperNEAT](http://eplex.cs.ucf.edu/hyperNEATpage/HyperNEAT.html), the neuroevolution method used in Chromaria. These parameters determine the activation functions for new hidden nodes added via mutation. 

Each type of CPPN has its own list of functions, so you can use different sets of functions and parameters if you'd like.

The following activation functions are supported in Chromaria: Bipolar sigmoid, Error sign, Gaussian, Inverse absolute sigmoid, Modulus, Null function, Plain sigmoid, Reduced sigmoid, Sigmoid approximation, Sign function, Sine, Steepened sigmoid, Steepened sigmoid approximation, Step function. ** Function names must be written exactly as listed, with only the first letter capitalized. **

Each activation function is followed by the probability of selecting that function. Make sure the probabilities within each list sum to 100. 

## Creature Options
* Required distance from center - the number of body lengths an individual must be from the center to plant successfully, assuming it meets all other criteria. Setting this value to 0 means individuals can plant where they are born without moving at all.
* Initial heading - value is in radians with range [-3.14, 3.14]. 0 points north. 
* Rotation speed - value is in degrees.
* Movement speed - this value is coupled with rotation speed, so if you change it drastically, you may also want to adjust the rotation speed to compensate.
* Tolerated difference between sensor field contents / body color ratios for planting - range for this number is [0,8], with 0 requiring perfect matching and 8 not requiring any matching at all (any planting attempt succeeds). 
* Texture width - maximum creature size, in pixels. 

## Snapshot Options
* Number of creatures per folder - this value has been determined experimentally. Increasing it substantially will likely result in the Windows file system becoming overwhelmed, potentially crashing your computer. ;)

The other three parameters specify file naming conventions for 1) the individuals found and logged during open evolution and 2) the static background (including all previously planted individuals), which is recorded when a new snapshot is made.

## Default NEAT Parameters
See [the HyperNEAT users page](http://eplex.cs.ucf.edu/hyperNEATpage/HyperNEAT.html).

## Debug Mode Options
These options should all remain unchecked when running non-debug modes.
