This mode will allow you to replay an open evolution run after it has finished, allowing you to revisit the world and see what things looked like in the middle of the run.

# Prerequisites
* Folder of log files from an open evolution run
* chromaria-params.txt from the run to be replayed

# Instructions
1. Navigate to the build folder

2. Open the folder of log files. It will be filed with a series of integer-numbered _snapshot folders_. 

3. Select a snapshot folder number from which to start the replay.

4. Edit Chromaria-params.txt
	- **Do not use Notepad.** The file will display incorrectly.
	- Make sure Run Mode is set to "Replay existing run" (uncheck any other Run Mode options)
	- In the Replay Options section, edit the snapshot folder number
	- **Do not modify any other parameter settings.** Doing so will result in inaccurate replay.

5. Double click Chromaria.exe. It may take awhile (up to 30 seconds) for the replay to start.

6. Press 'o' on your keyboard to start the run. You may pause at any time by pressing 'p', and un-pausing by pressing 'o' again.

7. Click the 'x' in the upper right corner to exit.

Repeat steps 3-7 to replay from different points in evolution.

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
* Check the Replay Options section of chromaria-params.txt. Does this snapshot folder number actually exist in the logs folder?
* Check the Snapshot Options section of chromaria-params.txt. Does the file configuration seem to match what you see in the snapshot folder? (If not, you may not be using the original params file.) 
* If you still have problems after checking the above conditions, email Lisa: lsoros at cs.ucf.edu.