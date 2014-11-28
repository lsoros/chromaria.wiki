Before attempting to run novelty search, please read the Chromaria Experiment section of [the introductory Chromaria paper](http://eplex.cs.ucf.edu/publications/2014/chromaria-alife14). 

Chromaria's Open Evolution mode requires a preexisting _initial seed_, which includes a CPPN-encoded morphology and separate CPPN controller. Currently, the only available morphologies are included in the Genomes folder. Matching controllers can be found in the folder, though alternately new controllers can be evolved using [novelty search](https://github.com/lsoros/chromaria/wiki/Running-Novelty-Search).

# Prerequisites
* .xml file containing a morphology CPPN
* .xml file containing a controller CPPN (i.e. one evolved via novelty search)

(Note: Sample morphologies and controllers are included in the Genomes folder.)

# Instructions
1. Make sure the following files are in the same directory as Chromaria.exe:
	- .xml file containing the initial seed morphology CPPN
	- .xml file containing the initial seed controller CPPN
	- chromaria-params.txt
	- Lidgren.Network.dll
	- MonoGame.Framework.dll
	- OpenTK.dll
	- SharpDX.Direct3D.xml
	- SharpDX.DXGI.xml
	- SharpDX.MediaFoundation.xml
	- SharpDX.XAudio2.xml
	- SharpDX.xml
	- Tao.Sdl.dll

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
* Are the files listed in step 1 in the same folder as Chromaria.exe?
* Check the Initial Seed section of chromaria-params.txt. Is there a typo in either of the .xml file names?
* If you still have problems after checking the above conditions, email Lisa: lsoros at cs.ucf.edu.