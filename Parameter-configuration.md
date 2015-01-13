This page describes all of the options in chromaria-params.txt. Configuring these options will allow you to run a variety of experiments without having to recompile the source code. 

**Do not use Notepad to open the parameters file.** The file may display incorrectly.

# Parameters File Format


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


## Initial Seed


## Main Loop Options


## Replay Options


## General World Configuration


## CPPN Activation Function Selection Probabilities


## Creature Options


## Snapshot Options


## Default NEAT Parameters


## Visualization Options


## Debug Mode Options

