# Welcome
Thank you for picking fText, demonnic's library for formatting text in Mudlet!
fText is currently comprised of 3 main parts, the string formatter, a reusable string formatter, and a tablemaker for creating formatted, complex text displays. 

## fText: the basis of it all
Born from a series of functions I wrote due to a request in the old irc help channel, I recently had reason to look back over them and I cringed so hard I almost pulled a face muscle. So I rewrote them to be one function, and then created wrappers to access the specific functionality of the old functions. 

Point being, fText is responsible for actually taking a table of formatting options and a string and churning out the formatted string. You can read about it [here](https://github.com/demonnic/fText/wiki/fText).

## TextFormatter: now reusable and adjustable
But I wasn't done yet, oh no. I grew tired of saving tables of formatting options and passing them into fText over and over. I needed something which would format text the same way, every time. But which I could also change parameters on. So I made the TextFormatter, which works like fText except it keeps track of its own internal formatting options. You can read about it [here](https://github.com/demonnic/fText/wiki/TextFormatter)

## TableMaker: but wait, there's more!
But honestly, my end goal was always to be able to display fully formatted sheets of text in the main console or a miniconsole. Why should labels get all the fancy formatting fun? It's downright despicable discrimination dangnabbit. Ok not really, but I felt it was past time to get something put together and released, as I couldn't find anything that covered this when I went looking. You can read about it [here](https://github.com/demonnic/fText/wiki/TableMaker)