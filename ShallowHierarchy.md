> Our experience is that systems we produce this way tend towards
> very flat class hierarchies. This avoids well-known problems, such
> as the Fragile Base Class [12], which make systems harder to
> understand and modify.
>
> —["Mock Roles, Not Objects", Freeman, Price, et al.](http://jmock.org/oopsla2004.pdf)

> It is also notable that the Feynman lectures (3 volumes) write about all of physics in 1800 pages, using only 2 levels of hierarchical headings: chapters and A-level heads in the text. It also uses the methodology of sentences which then cumulate sequentially into paragraphs, rather than the grunts of bullet points. Undergraduate Caltech physics is very complicated material, but it didn't require an elaborate hierarchy to organize.
>
> —Edward Tufte

> [T]he Unix tradition of modularity is one of thin glue, a minimalist approach with few layers of abstraction between the hardware and the top-level objects of a program. Part of this is the influence of C. It takes serious effort to simulate true objects in C. Because that's so, piling up abstraction layers is an exhausting thing to do. Thus, object hierarchies in C tend to be relatively flat and transparent. Even when Unix programmers use other languages, they tend to want to carry over the thin-glue/shallow-layering style that Unix models have taught them.
>
> —[Eric S. Raymond](http://www.catb.org/esr/writings/taoup/html/unix_and_oo.html)