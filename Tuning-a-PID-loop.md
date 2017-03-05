PID loop tuning has eaten up massive amounts of time in tuning appropriate constants for our loop.

There are a number of helpful resources online to tune your loop, like [this one](http://innovativecontrols.com/blog/basics-tuning-pid-loops), but there's no reason not to share what we've learned here as well!  That's what the team wiki is for, after all.
Things we've learned, in no particular order:
+ Both P and I will tend to decrease the initial rise time, and both will tend to cause a higher overshoot of the setpoint.  P will allow the loop to immediately start decreasing, while I will hold the overshoot for a few seconds, depending on your I constant
+ If you're consistently sitting below or above your setpoint, try increasing I.  It's the most effective in reducing steady state error, but if you simply cannot allow the extended overshoot I can cause, increase P.  It isn't as effective, but if the system is frequently disturbed, P may be better, as I would cause long-term overshoots in that situation.
+ D is your friend, it decreases overshoot and settling time, without reducing its efficiency or rise time.  Keep in mind though, that D can't cure all ills, it doesn't increase rise time or affect steady state error at all.  Unfortunately, you still need at least P.
