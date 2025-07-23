An **operating error** is an expected but erroneous or exceptional condition that occurs when running a program. Examples:

- a network request timed out
- a client provided invalid credentials
- the JSON payload was too large
- the requested username is already taken

Programmers need to anticipate and handle these error conditions, and tell the user why their request couldn't be processed.

Operating errors contrast with **programmer errors**, or as I like to call them, "**goofs**." A goof happens when the programmers meant one thing but said another, or perhaps [didn't mean anything at all](Garblehoop). As a result of the goof, the program does something that, according to its own internal logic, should not be possible. The only reasonable way for a program to respond when a goof is discovered is to crash. By definition, **if your program is wrong, it cannot recover from the error.**

> Assertions detect programmer errors. Unlike operating errors, which are expected and which must be handled, assertion failures are unexpected. The only correct way to handle corrupt code is to crash. Assertions downgrade catastrophic correctness bugs into liveness bugs. 
>
> —[tigerbeetle](https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/TIGER_STYLE.md)