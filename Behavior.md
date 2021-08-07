> The basis of the [specification] technique is a [view](36Views) of a program module as a device with a set of switch inputs and read-out indicators. The technique specifies the possible positions of the input switches and the effect of moving the switches on the values of the readout indicators. We insist that the values of the readout indicators be completely determined by the previous values of those indicators and the positions of the input switches. 
>
> —[David Parnas, "A Technique for Software Module Specification with Examples", 1972](http://www.laputan.org/pub/papers/p330-parnas.pdf)

The behavior of an [[Object]] is the set of possible sequences of [[Message]]s crossing its boundary.

For example, consider the behavior of a simple increment/decrement counter. If we represent messages going into the counter as `x ->` and messages coming out as `y <-`, place sequences of messages between `[]` square brackets, and use `{}` set notation, the (partial) behavior looks like this:

```
{
  []
  [
    inc ->
    1 <-
  ]
  [
    dec ->
    -1 <-
  ]
  [
    inc ->
    1 <-
    inc ->
    2 <-
  ]
  ...
}
```

That is, one possible sequence of messages is `[]`, the empty sequence. If we increment once, we get `1` back. If we decrement once we get `-1`. If we increment twice we get first `1` and then `2`. And so on.

One implication of this view of behavior is that it is not possible to exhaustively specify the behavior of a software system, even one as simple as a counter! The set of possible sequences of messages is infinitely large.

However, it is also apparent that one can choose certain representative examples of the behavior to form the basis of a specification. These can then be directly turned into test cases. Software that passes all the test cases is likely (if its implementation follows [[OccamsRazor]]) to correctly implement the specification.