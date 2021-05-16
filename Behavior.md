> The basis of the [specification] technique is a [view](36Views) of a program module as a device with a set of switch inputs and read-out indicators. The technique specifies the possible positions of the input switches and the effect of moving the switches on the values of the readout indicators. We insist that the values of the readout indicators be completely determined by the previous values of those indicators and the positions of the input switches. 
>
> —[David Parnas, "A Technique for Software Module Specification with Examples", 1972](http://www.laputan.org/pub/papers/p330-parnas.pdf)

The behavior of a [[System]] is the set of possible sequences of [[Message]]s crossing its boundary (if the system is conceptualized as an [[Object]]).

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