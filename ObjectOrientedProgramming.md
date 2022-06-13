Object-oriented programming (OOP) is a technique named and popularized by [[AlanKay]], though it actually predates him by quite a bit. An object-oriented system is one where almost all of the code is contained in [[Method]]s.

This definition of OOP is not the traditional one, but it is precise. The precision is made possible by my peculiar definition of "[[Method]]".

It follows from this definition that just because [[Object]]s and [[Class]]es are present doesn't mean the system is object-oriented. In order to be an OO system, objects must have [[State]], and the [[Method]]s of each [[Object]] must [[Access]] its [[State]]. Very often, I see people writing "object-oriented" systems in which there are classes and objects, but the objects are not stateful. This is simply [[ProceduralProgramming]] dressed up in an object-oriented costume.

## Criticism

Historically, industrial OOP has focused on using objects to model entities. This history, combined with OOP's insistence on encapsulation of data and behavior, has probably set the industry back 20 or 30 years. In 2022, we are only just beginning to recover.

The use of objects to model entities is not an anomalous antipattern invented by novices. It's claimed as _the_ strength of OOP, and touted by experts. [In 2002, Guy Steele wrote this](https://dreamsongs.com/ObjectsHaveNotFailedNarr.html):

> The main strengths of object-oriented programming are that it encourages the abstraction and encapsulation of state, and that objects are a good model for most entities in the real world.