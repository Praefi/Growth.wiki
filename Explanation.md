The question is: How do i understand what the code is saying?

Lets start: At first, the game is played on a field F€N^mxn. In fact, only the squares (i, j)€N^2 wit i€{1, ..., m-2}, j€{1, ..., n-2} are being used for the game.
These squares have different states of being, they can be owned by a player, dead, or in advanced gamemodes hold by objects with different abilities and meanings for the game.
The mechanism every game of Growth is bound to is easy explaned, but its results are not easy predicted at the beginning of playing. The squares of you are the organism you are playing with, a square of yours dies, that means turning into a dead square, if there are less than 2 or more than 3 other squares of you are surrounding it. The surrounding are the 8 squares around. The near-by are the four squares directly around.
