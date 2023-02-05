A method is a [[Routine]] that can [[Access]] in-process [[State]] within a certain [[LexicalScope]]. To be useful _as a method_ (rather than just a [[Function]]), a method must thus reference [[FreeVariables]]. For the purposes of this definition, a method may not have [[Effect]]s.

This definition is inspired by the [[ObjectsAreClosures]] equivalence. I consider [[AlgebraicType]] systems more worthwhile than [[ClassicalInheritance]], so I treat closures as the primary concept.

