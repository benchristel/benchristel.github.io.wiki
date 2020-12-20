Object-oriented programming (OOP) is a technique pioneered by [[AlanKay]]. An object-oriented system is one where almost all of the code is contained in [[Method]]s.

This definition of OOP is not the traditional one, but it is precise. The precision is made possible by my peculiar definition of "[[Method]]".

It follows from this definition that just because [[Object]]s and [[Class]]es are present doesn't mean the system is object-oriented. In order to be an OO system, objects must have [[State]], and the [[Method]]s of each [[Object]] must [[Access]] its [[State]]. Very often, I see people writing "object-oriented" systems in which there are classes and objects, but the objects are not stateful. This is simply [[ProceduralProgramming]] dressed up in an object-oriented costume.