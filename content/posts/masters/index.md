+++
date = '2026-12-30T17:26:57Z'
draft = true
title = "My Master's project"
[params]
    math = true
+++

Hello hello. Between July and now I tried writing another post on a neat play I found, *The Visit* by Friedrich Dürrenmatt. It's a very interesting play about a down-on-its-luck village being visited by a woman who grew up there, left for certain reasons and made a fortune for herself. The characters have their own interesting ideas of justice and morality, and I managed to get some of my thoughts down but I didn't finish my deep reading of the play so that essay will have to wait.

Instead I have something more numerical to talk about. Specifically, the final year project to which I'm dedicating a lot of blood, sweat, toil and tears (no hyperbole intended). It involves a lot of different areas of pure maths, but the thing I really appreciate about it is that its motivation is number theoretic. Why? Well, number theoretic problems are generally easier to state to an engineer or a physicist or any of the non-mathematicians I know, than a problem in group theory or commutative algebra or what have you. To paraphrase Simon Singh in *Fermat's Enigma*, any high schooler can understand the statement of Fermat's Last Theorem; understanding the proof is a whole other beast.

The motivating problem of my project is no different. This problem, conjectured by J. J. Sylvester in 1879, is as follows:
> **Problem 1:** Which primes \(p\) can be written as the sum \(p=x^3+y^3\) for some rational numbers \(x,y\)?

Except maybe for clarifying the term "rational number", this is quite comprehensible for a non-mathematician. As a matter of fact, while explaining this theorem to someone in French class, out of caution I asked them if they knew what a prime number was; they replied, with some indignation, that of course they did.

Needless to say, if the proof of the theorem (which was completed [this September](https://arxiv.org/abs/2609.14893)) only used maths as elementary as its statement, then my excitement over it would've been very short-lived. Thankfully, this is far from the case: in fact, just like the aforementioned Last Theorem, the proof of Sylvester's conjecture is tied to an intriguing object of pure maths called an *elliptic curve*. Specifically, our original number theory problem is equivalent to the following elliptic curve problem:

> **Problem 2:** For which primes \(p\) does the elliptic curve \(x^3+y^3=p\) have points \((x,y)\) where \(x,y\) are rational?

This begs the question of what an elliptic curve actually is. While I'm not a great maths communicator -- I'd encourage the interested person to read *Fermat's Enigma* or try [this video](https://www.youtube.com/watch?v=6gCaEeBNlnk) -- I'll give its two defining properties. Firstly, it is a *cubic curve*, which is to say that it is a set of all points \((x,y)\) satisfying the cubic equation \(x^3+y^3=p\). Secondly, it is *smooth*, which just means that there are no kinks nor sharp bits on any part of the curve. To give you an idea of what such a curve might look like, I've plotted below the curve \(x^3+y^3=2\) using Desmos:

![Plot of an example of an elliptic curve](desmos-graph.svg)

In the context of Sylvester's conjecture, 2 is a particularly nice prime as we can immediately spot the sum \(1^3+1^3=2\) -- this corresponds to the labelled point \((1,1)\) on the curve. By the way, it turns out that this is the only rational point on the above curve. This might come off as strange, given that the curve looks like it has an infinite number of points, but this can be explained by the *field* we define the curve on. The curve in the image is defined over the field of decimal numbers, which mathematicians call the *real numbers*: in other words, the image describes the set of all points \((x,y)\) where \(x,y\) are real numbers satisfying \(x^3+y^3=2\). In particular, all elliptic curves over the real numbers have an infinite number of points. On the other hand, our problem asks how many of these points have coordinates \(x,y\) which are rational -- effectively, we're thinking about the same curve from a different perspective.

This observation does have the consequence that we can't judge the number of rational points an elliptic curve has, just by staring at its graph in the real numbers. To illustrate this, here's the graph of \(x^3+y^3=7\):

![Plot of another example of an elliptic curve with infinitely many rational points](desmos-graph2.svg)

This graph looks just like the last one, but these curves have a big difference: this elliptic curve has infinitely many rational points! This goes to show that working out whether an elliptic curve has finitely or infinitely many rational points will require more sophisticated tools. It helps to have a term for this, so we define the *rank* of an elliptic curve as (roughly speaking) a guide to how many rational points it has. There's a bit more to the definition than that, but the key bit is that an elliptic curve with finitely many rational points, like \(x^3+y^3=2\), has a rank of zero, and a curve with infinitely many points, like \(x^3+y^3=7\), has a rank greater than zero.

Let's take a breath. We started off interested in Problem 1, which is a problem purely about numbers, but we turned it into Problem 2, to do with elliptic curves. Then we introduced the *rank* of an elliptic curve, which sort of encodes the size of its set of rational points. It turns out that this is precisely the quantity we're interested in, and we can again rewrite our problem as follows:

> **Problem 3:** For which primes \(p\) does the elliptic curve \(x^3+y^3=p\) have a rank greater than zero?

This is progress... right? The issue is that computing the rank of an elliptic curve is really hard. In fact, there's a lot we don't know about the rank: we don't have an algorithm to compute it for any elliptic curve; we don't know whether there is a [maximum possible rank](https://en.wikipedia.org/wiki/Rank_of_an_elliptic_curve#Largest_known_ranks); we *think*, but aren't completely sure whether the average rank is 1/2 (the Aleph 0 video I linked earlier talks about this!). 