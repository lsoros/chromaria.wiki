This mode will allow you to replay one individual without any other Chromarians in the environment. It is particularly useful for checking the results of a novelty search.

# Prerequisites
* .xml file containing a morphology CPPN
* .xml file containing a controller CPPN (i.e. one evolved via novelty search)

(Note: Sample morphologies and matching controllers are included in the Genomes folder.)

# Instructions
1. Make sure the following files are in the same directory as Chromaria.exe:
	- .xml file containing the morphology CPPN
	- .xml file containing the controller CPPN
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
	- Make sure Run Mode is set to "Replay one individual" (uncheck any other Run Mode options)
	- In the Initial Seed section, set the Morphology and Controller filenames to match the CPPNs you'd like to replay

3. Double click Chromaria.exe

4. Press 'o' on your keyboard to start a loop of the individual's behavior.

5. Click the 'x' in the upper right corner to exit when you are finished

# Troubleshooting
* Are the files listed in step 1 in the same folder as Chromaria.exe?
* Check the Initial Seed section of chromaria-params.txt. Is there a typo in either of the .xml file names?
* If you still have problems after checking the above conditions, email Lisa: lsoros at cs.ucf.edu.