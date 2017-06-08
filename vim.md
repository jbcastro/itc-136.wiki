VI
Older/Grumpier
	Netw





tcc -o hello hello.c

./hello


I indicates insert

delete with dd

shif-u to undo

<:w> writes without quitting

<:q!> quits without writing

<:wq> to write and quit

<:wq!> write and quit no matter what (! forces the command)


<$> to end of the line

<0> to start of the line


File:

<gg> top

<:$> bottom



<dd> Delete

<u> Undo


To get to command mode=<esc>

Working on multiple files:

:split filename

*to move between windows ctl-w-w or ctl-w ctl-w


<:hide> gets rid of window


Search

/whatyou'researchingfor (press n to go to the next match)


Modes:

<i> for insert, <esc> for command mode


Search and replace:

: puts us into command mode

%s tells us to search and replace through the entire file

/8 is the thing we are searching and replacing

/Eight is the thing we are replacing 8 with

/g means globally

%s/8/Eight/gc asks to confirm

%s/8/Eight/g does all of them at once


:set paste

Allows you to paste and maintain formatting