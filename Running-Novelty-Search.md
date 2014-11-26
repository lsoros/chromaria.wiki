Note: before attempting to run novelty search, please read the Chromaria Experiment section of [the introductory Chromaria paper](http://eplex.cs.ucf.edu/publications/2014/chromaria-alife14). 

Chromaria's Open Evolution mode requires a preexisting _initial seed_, which includes a CPPN-encoded body and separate CPPN brain. 

These instructions will show you how to use Chromaria's built-in novelty search to find a suitable controller CPPN.

# Prerequisites
* An XML file containing a body CPPN

(Note: 2 sample bodies are included in chromaria/cppns)

# Instructions
1. Edit Chromaria-params.txt
	- Make sure Run Mode is set to New Novelty Search (uncheck any other Run Mode options)
	- Review the Novelty Search section and adjust the default parameters  necessary
	- In the Initial Seed section, edit Morphology to be the body CPPN filename
	- Advanced users may additionally want to fine tune the following sections: Behavior Vector Weights, General World Configuration, CPPN Activation Function Selection Probabilities, Creature Options, and Default NEAT Parameters.

2. Make sure the following files are in the same directory as Chromaria.exe:
	- the .xml file containing the body CPPN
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

3. Double click Chromaria.exe

4. Press 'o' on your keyboard to start the run

5. Click the 'x' in the upper right corner to exit

6. Check the results using the [Replay One Individual](https://github.com/lsoros/chromaria/wiki/Replaying-One-Individual) option

7. Optionally, copy chromaria-params.txt and save it somewhere memorable - if you modify the Creature Options section of this file and then use it to run Novelty Search, individuals' behaviors may be different during replay than when they were evolved

# Troubleshooting
* Are the files listed in step 2 in the same folder as Chromaria.exe?:
* Check the Initial Seed section of chromaria-params.txt. Is there a typo in the .xml file names?
* If you still have problems after checking the above conditions, email Lisa: lsoros at cs.ucf.edu.