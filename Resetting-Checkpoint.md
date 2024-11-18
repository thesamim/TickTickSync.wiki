# Resetting Checkpoint

TickTick is getting more and more persnickety about the Checkpoint value. The Checkpoint value is a Unix time stamp indicating (supposedly) the last time TickTick returned data. Sometimes it needs to be reset.


## Method
1. Got to https://www.unixtimestamp.com/
1. In the "Enter Date and Time" section, put in the date you started using TickTick (roughly, it doesn't have to be exact.)
1. Click on Convert
1. Copy the Unix Time Stamp
1. In your data.json file (`<your vault root>\.obsidian\plugins\tickticksync\data.json`) There is an entry as follows:
    
    `"checkPoint": 1729052583469,`
1. replace the value there with the value that you just copied.
1. restart Obsidian
