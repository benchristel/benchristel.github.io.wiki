An object is a container for [[State]]. A [[UnitOfCode]] that can [[Access]] an object can also access the [[State]] it contains; however, access to the state is often mediated and controlled by [[Method]]s.

Objects can be defined recursively as follows:

Base case: A [[Method]] is an object.

Recursive case: Members of an [[AlgebraicType]] are objects if any of the [[Limb]]s of the type are objects. Thus, any type that holds [[Method]]s is an object. Usually an object is represented as a [[ProductType]] where every [[Limb]] is a method.