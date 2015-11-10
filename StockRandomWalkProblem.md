The stock's lognormal distribution points that the stock price may be a random walk problem. Or may be?
I guess the stock price's changing will not only be a random walk problem, Most of that may be it likes a random walk.

The random walk's hypothesis is that each step of that walk is independent on pre step. But in real market that won't be
true. Each step's increase will encourage more people buy that stock and will cause the price increase more.
And each step's decrease will encourage more people sell there stock and will cause the price decrease more.

The way to prove that is just check if the stock price still normally distributed by given pre-step's price. If so, the 
stock may be really a random walk problem, and I should study that kind of knowledge to solve the stock price's problem.

So I counted the probability of increase after one given increase(5%), and it's still normal distribution. Even when I
counted the increase after 3 given increase the stock price's growth is still fitting the normal distribution. 

Oh maybe not.

I wrote a program that see if the price continully growth has anything to do with the next day's stock price. the result
is yes. as the price climing in the last n days, the probability of increase at day n+1 is increasing. but not always. 
if when n=8 the result will decrease a little bit then the inc/dec will grow after 4 days later.