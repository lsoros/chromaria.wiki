Note: before attempting to run novelty search, please read the Chromaria Experiment section of [the introductory Chromaria paper](http://eplex.cs.ucf.edu/publications/2014/chromaria-alife14). 

Chromaria's Open Evolution mode requires a preexisting _initial seed_, which includes a CPPN-encoded body and separate CPPN brain. 

These instructions will show you how to use Chromaria's built-in novelty search to find a suitable controller CPPN.

# Prerequisites
* An XML file containing a CPPN body
(Note: 2 sample bodies are included in chromaria/cppns)

# Instructions
1. Edit Chromaria-params.txt
	- Make sure the run mode is set to New Novelty Search (unchecked any other run modes)
	- Review the Novelty Search section and adjust the default parameters as necessary
	- Advanced users may additionally want to fine tune the CPPN Activation Function Probabilities, Creature Options, Default NEAT Parameters, General World, and Behavior Vector Weights sections.

2. Double check that the body CPPN's XML file is in the same folder as Chromaria.exe an Chromaria - params.txt

3. Double click Chromaria.exe

4. Press 'o' to start the run

5. Click the 'x' in the upper right corner to exit

6. Check the results using the Replay One Individual option

7. Save the chromaria-params.txt file somewhere memorable - you'll need it to review the search results