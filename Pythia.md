## What is Pythia?

Pythia is an online oracle and list of publicly available JavaCard-s, which can be easily programmed.
Think of it as a combination of [JavaCardBuyersGuide](https://github.com/martinpaljak/GlobalPlatformPro/tree/master/docs/JavaCardBuyersGuide), [JCAlgTest](https://www.fi.muni.cz/~xsvenda/jcalgtest/) and [smartcard_list.txt](http://smartcard-atr.appspot.com/)

It looks at some publicly readable information from the card (ATR, CPLC, Key template) and responds with readily available information about the card - what it can do (JCAlgTest), where it can be bought (Buyers Guide), and how it could be accessed (automagic keying information for GlobalPlatformPro). If a match exists, loading applications to the card is as easy as typing `gp -pythia -install <applet.cap>`


## Why such a weird name?
Because maybe naming it "Oracle" would be a red herring. And because https://en.wikipedia.org/wiki/Pythia

## Reading materials
- https://curiosity.com/topics/ancient-greek-temples-were-purposely-built-over-fault-lines-curiosity
