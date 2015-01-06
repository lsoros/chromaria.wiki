Before attempting to run open evolution, please read the Chromaria Experiment section of [the introductory Chromaria paper](http://eplex.cs.ucf.edu/publications/2014/chromaria-alife14). 

Chromaria's Open Evolution mode requires a preexisting _initial seed_, which includes a CPPN-encoded morphology and separate CPPN controller. The [Seed Generator](https://github.com/lsoros/seed-generator) can be used to interactively evolve new morphologies, followed by a [novelty search](https://github.com/lsoros/chromaria/wiki/Running-Novelty-Search) to find a corresponding controller. Alternately, some premade starter morphologies have been included in the Genomes folder along with matching controllers. 

# Prerequisites
* .xml file containing a morphology CPPN
* .xml file containing a controller CPPN (i.e. one evolved via novelty search)

(Note: Sample morphologies and controllers are included in the Genomes folder.)

# Instructions
1. Navigate to the build folder

2. Edit Chromaria-params.txt
	- **Do not use Notepad.** The file will display incorrectly.
	- Make sure Run Mode is set to "New evolution run" (uncheck any other Run Mode options)
	- In the Initial Seed section, set the Morphology and Controller filenames appropriately
	- Review the Main Loop Options section and optionally adjust the default parameters
	- Advanced users may optionally want to fine tune the following sections: General World Configuration, CPPN Activation Function Selection Probabilities, Creature Options, and Default NEAT Parameters.

3. Double click Chromaria.exe

4. Press 'o' on your keyboard to start the run. You may pause at any time by pressing 'p', and un-pausing by pressing 'o' again.

5. The application will automatically close when it reaches the max number of genomes specified in chromaria-params.txt ("Max number of genomes generated" under Main Loop Options). You can then replay the run from intermediate points after the run is finished.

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
* Does build/Genome contain morphology and controller CPPNs for the initial seed?
* Check the Initial Seed section of chromaria-params.txt. Is there a typo in either of the .xml file names?
* If you still have problems after checking the above conditions, email Lisa: lsoros at cs.ucf.edu.