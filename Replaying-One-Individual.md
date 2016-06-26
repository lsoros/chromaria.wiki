This mode will allow you to replay one individual without any other Chromarians in the environment. It is particularly useful for checking the results of a novelty search.

# Prerequisites
* .xml file containing a morphology CPPN
* .xml file containing a controller CPPN (i.e. one evolved via novelty search)
* .dat file containing initial background. 

(Note: Sample morphologies and matching controllers are included in the Seeds folder. Sample backgrounds are included in the Backgrounds folder.)

# Instructions
1. Navigate to the build folder

2. Edit Chromaria-params.txt
	- Make sure Run Mode is set to "Demo individual" (uncheck any other Run Mode options)
	- In the Initial Seed section, set the Morphology and Controller filenames to match the CPPNs you'd like to replay

3. Double click Chromaria.exe

4. Press 'o' on your keyboard to start a loop of the individual's behavior.

5. Click the 'x' in the upper right corner to exit when you are finished

# Troubleshooting
* Check the build folder for the following components:
	- Seeds folder
        - Backgrounds folder
	- Chromaria.exe
	- chromaria-params.txt
	- Lidgren.Network.dll
	- MonoGame.Framework.dll
	- OpenTK.dll
	- Tao.Sdl.dll
* Does build/Seeds contain morphology and controller CPPNs for the individual to be replayed?
* Does build/Backgrounds contain a .dat file for your background?
* Check the Initial Seed section of chromaria-params.txt. Is there a typo in either of the .xml file names?
* If you still have problems after checking the above conditions, email Lisa: lsoros at cs.ucf.edu.