This mode will allow you to replay one individual without any other Chromarians in the environment. It is particularly useful for checking the results of a novelty search.

# Prerequisites
* An .xml file containing a body CPPN
* An .xml file containing a controller CPPN (i.e. one evolved via novelty search)

(Note: 2 sample bodies with matching sample controllers are included in chromaria/cppns)

# Instructions
1. Edit Chromaria-params.txt
	- Make sure Run Mode is set to "Replay one individual" (uncheck any other Run Mode options)
	- In the Initial Seed section, set the Morphology and Controller filenames to match the CPPNs you'd like to replay

2. Make sure the following files are in the same directory as Chromaria.exe:
	- the .xml file containing the morphology CPPN
	- the .xml file containing the controller CPPN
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

4. Press 'o' on your keyboard to start a loop of the individual's behavior.

5. Click the 'x' in the upper right corner to exit when you are finished