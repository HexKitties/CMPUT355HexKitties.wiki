# Fourth meeting:

## Meeting Schedule:
    Date: Nov 17 2020
    Start Time: 10:00 pm
    End Time: 11:00 pm
    Attendants: Everyone

## What We Discussed:

1. Wait for how long when generating the next move? (10 sec)
2.  Main trained board size: 5x5 (different board size can be trained, but we will stick with this for now)
3. Bugs:
> * does not update display properly when AI player is figuring out the next step
> * stuck in the program when Monte Carlo is searching for the next step (probably print a loading message for better user experience)
> * test algo's performance (currently is using 10 seconds for Monte Carlo search, and the choices made are satisfying so far)
> * starting player changed for the next game (default starting player should always be red)
> * player mode is changed back to real player mode when a game ends
> * undo button bug in AI player mode (should undo the AI's last move too)

## Work distribution(merging with hex_v3.py): 
Member | Tasks
--- | ---
Youwei | Winning message, Draw winning path (blink)
Siyuan & Jiaxin | Optimize current Monte Carlo simulation, Performance: compete with other players (winning probability)
Yuxin | Store new trained data in a file, Retrieve trained data
Jeremy | fix mode changing bug, fix update display bug, fix next starting player bug

#### Later
1. “Dead” bug:
stuck in the program for 10 secs (loading...)
2. user gets to choose Monte Carlo thinking time

## Next meeting time:
Sunday, Nov 22: 10:00 pm