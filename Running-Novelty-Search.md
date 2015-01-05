Before attempting to run novelty search, please read the Chromaria Experiment section of [the introductory Chromaria paper](http://eplex.cs.ucf.edu/publications/2014/chromaria-alife14). 

Chromaria's Open Evolution mode requires a preexisting _initial seed_, which includes a CPPN-encoded morphology and separate CPPN controller. 

These instructions will show you how to use Chromaria's built-in novelty search to find a suitable controller CPPN for an existing morphology (either one of the included samples or a morphology generated through the [Seed Generator](https://github.com/lsoros/seed-generator)).

# Prerequisites
* .xml file containing a morphology CPPN

(Note: sample morphologies are included in the Genomes folder.)

# Instructions
1. Navigate to the build folder

2. Edit Chromaria-params.txt
	- **Do not use Notepad.** The file will display incorrectly.
	- Make sure Run Mode is set to "New novelty search" (uncheck any other Run Mode options)
	- Review the Novelty Search section and optionally adjust the default parameters
	- In the Initial Seed section, set Morphology to the appropriate filename
	- Advanced users may optionally want to fine tune the following sections: Behavior Vector Weights, General World Configuration, CPPN Activation Function Selection Probabilities, Creature Options, and Default NEAT Parameters.

3. Double click Chromaria.exe

4. Press 'o' on your keyboard to start the run. Successful planters will be stored in a new folder called "planters".

5. Click the 'x' in the upper right corner to exit.

6. Optionally, copy chromaria-params.txt and save it somewhere memorable - if you modify the Creature Options section of this file and then use it for another run mode, individuals' behaviors may be different during replay or open evolution than when they were initially evolved.

7. Check the results using the [Replay One Individual](https://github.com/lsoros/chromaria/wiki/Replaying-One-Individual) option.

8. Select a controller and [run open evolution](https://github.com/lsoros/chromaria/wiki/Running-Open-Evolution). 

# Troubleshooting
* Check the build folder for the following components:
	- Content/Vera.xnb
	- Genomes folder
	- Chromaria.exe
	- chromaria-params.txt
	- Lidgren.Network.dll
	- MonoGame.Framework.dll
	- OpenTK.dll
	- Tao.Sdl.dll
* Does build/Genome contain a morphology CPPNs for the intial seed?
* Check the Initial Seed section of chromaria-params.txt. Is there a typo in the .xml file names?
* If you still have problems after checking the above conditions, email Lisa: lsoros at cs.ucf.edu.