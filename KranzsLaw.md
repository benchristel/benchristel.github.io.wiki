(also known as **Scrappy's Law**)

**Kranz's Law** is an [eponymous law of software](List:EponymousLaws) named after Gene Kranz, who demonstrated its application during the Apollo 13 crisis.

Kranz's Law says:

> Things eventually get used just for their inherent properties and effects, without regard for their intended purpose.

## Comparison to Hyrum's Law

Kranz's law is superficially similar to Hyrum's Law. [[HyrumsLaw]] says,

> With a sufficient number of users of an API,<br>
> it does not matter what you promise in the contract:<br>
> all observable behaviors of your system<br>
> will be depended on by somebody.

In other words: users will come to depend on undocumented functionality. Kranz's law says something slightly different: that users will use _documented_ functionality for their own purposes, regardless of what the documentation says the functionality is _for_.

## Examples from history

> It is common in the history of technology (as well as biological evolution) that a mechanism developed for one purpose turns out to be useful for another.
>
> —[Gary Marcus](https://garymarcus.substack.com/p/reports-of-the-birth-of-agi-are-greatly)

> People performing roles in systems often do not perform the role suggested by the name the system gives that person, nor does the system itself perform the role that its name suggests.
>
> - People in systems do not actually do what the system says they are doing (Functionary's Falsity).
> - The system itself does not actually do what it says it is doing (The Operational Fallacy).
>
> —[Wikipedia on _Systemantics_](https://en.wikipedia.org/wiki/Systemantics)

### Unix Signals

> I insisted `SIGUSR1` and `SIGUSR2` be invented for BSD. People were grabbing system signals to mean what they needed them to mean for IPC, so that (for example) some programs that segfaulted would not coredump because `SIGSEGV` had been hijacked.
>
> This is a general principle — people will want to hijack any tools you build, so you have to design them to either be un-hijackable or to be hijacked cleanly. Those are your only choices.
>
> —[[KenArnold]] in [[TheArtOfUnixProgramming]]

### Apollo 13

![Gene Kranz: "I don't care about what anything was DESIGNED to do. I care about what it CAN do."](https://user-images.githubusercontent.com/693920/162485354-ec5cf091-6880-4a21-bf01-c4a736999f8b.png)

### troff macros

> The troff macro sets (_mm_, _me_, and my _ms_ package) were actually designed to push people away from format-oriented editing and toward content-oriented editing. [...] All of the macros lost out to people who were focused on producing one document, and controlling its appearance. [...] I frequently found secretaries who were using the .AU (author name) command just to produce italics, noticing that it did that, and then getting into trouble with its other effects.
>
> —[Mike Lesk](http://www.catb.org/esr/writings/taoup/html/ch18s01.html)

## Examples from popular culture

- https://xkcd.com/1172/

- > "You're going to have to shim those out," I said.
  >
  > "What's shim?"
  > 
  > "It's a thin, flat strip of metal. You just slip it around the handlebar under the collar there and it will open up the collar to where you can tighten it again. You use shims like that to make adjustments in all kinds of machines."
  > 
  > "Oh," he said. He was getting interested. "Good. Where do you buy them?"
  > 
  > "I've got some right here," I said gleefully, holding up a can of beer in my hand.
  >
  > He didn't understand for a moment. Then he said, "_What_, the _can_?"
  >
  > "Sure," I said, "best shim stock in the world."
  >
  > I thought this was pretty clever myself. Save him a trip to God knows where to get shim stock. Save him time. Save him money.
  >
  > But to my surprise he didn't see the cleverness of this at all. In fact he got noticeably haughty about the whole thing. Pretty soon he was dodging and filling with all kinds of excuses, and, before I realized what his real attitude was, we had decided not to fix the handlebars after all.
  >
  > [...] I believe now that he was actually offended at the time. I had had the _nerve_ to propose repair of his new eighteen-hundred-dollar BMW, the pride of a half-century of German mechanical finesse, with a piece of old _beer_ can!
  >
  > I should say, to explain this, that beer-can aluminum is soft and sticky, as metals go. Perfect for the application. Aluminum doesn't oxidize in wet weather—or, more precisely, it always has a thin layer of oxide that prevents any further oxidation. Also perfect.
  >
  > In other words, any _true_ German mechanic, with a half-century of mechanical finesse behind him, would have concluded that this particular solution to this particular technical problem was _perfect_.
  >
  > [...] I was seeing what the shim _meant_. He was seeing what the shim _was_.
  >
  > —_Zen and the Art of Motorcycle Maintenance_, pp. 57–59

## Examples from Personal Experience

> In [[James J.] Gibson's](https://en.wikipedia.org/wiki/James_J._Gibson) theory, people perceive the world around them not in terms of what it is, but in terms of what can be done with it, how it can be interacted with.
>
> —https://apperceptive.substack.com/p/ai-as-ux

### Github Stars

[I use Github stars](https://github.com/benchristel?tab=stars) not to indicate that I think a repo is _good_, but as a way of bookmarking repos that I might want to use someday. I have not used the vast majority of the repos I have starred. (And I never star things I use all the time—if something's part of my daily vocabulary, like React for instance, why would I need to keep a link to it?)

In this case, the _effect_ of starring something (that is, that it saves a link to the starred repo on my profile) is the most important thing, and the _intent_ of stars (to provide social proof of which repos are most useful) is irrelevant. What stars on Github _actually_ indicate, therefore, is not quality, but hype.

### Using Git branches to simulate removable media

I have a [repo called `A`](https://github.com/benchristel/a) in which I use Git branches to simulate the experience of removable media. Each branch is like a floppy disk. The branches share essentially no history and their content is entirely unrelated. This is obviously not the way Linus Torvalds intended Git to be used. But Git is a nearly perfect tool for doing this.

### Github and Phabricator code reviews

Here are some things that my coworkers and I frequently write in code review comments:

> Requesting changes to get this out of my review queue.

> Requesting changes to reduce the risk that someone merges
> this too soon.

When is a change request not a change request? When it's
made in the context of a rigid, automated system that can't
account for the nuances of human communication!

### Using Google Docs comments as sidenotes

Comments in Google Docs are intended to be for discussion. But since Google Docs lacks built-in facilities for sidenotes, comments are a convenient and reader-friendly way of adding sidenote-like text.

### Excel

https://www.joelonsoftware.com/2012/01/06/how-trello-is-different/

> Over the next two weeks we visited dozens of Excel
> customers, and did not see anyone using Excel to actually
> perform what you would call “calculations.” Almost all of
> them were using Excel because it was a convenient way to
> create a table.
>
> —Joel Spolsky

People use Excel to make grids and tables. The grid-ness of Excel is arguably valuable to more people
than its spreadsheet functionality is.

## Consequences of Kranz's Law

### Don't Remove Functionality

Even if you think some new feature makes an old
one obsolete, chances are it doesn't actually accommodate all the
same use cases.

### Users Will Work Around Restrictions You Impose—So Don't Restrict Them

Users know their needs better than you do.

Restrictions may have a legitimate purpose (Twitter's
140-character limit was intended for SMS compatibility) and
in this case workarounds (like tweet threads) may be an
acceptable tradeoff, and perhaps future features can turn
those "workarounds" into first-class citizens (c.f.
[[WorseIsBetter]]).

Also, more restrictions usually means more complicated code.
Why spend more money to build and test something that just
annoys users? Christin Gorman has a good talk on this, which
I unfortunately can't find on YouTube at the moment.

Martin Kleppmann observes that people tend to work around
overly-restrictive interfaces, leading to more opportunities
for "human error":

> [W]ell-designed abstractions, APIs, and admin interfaces
> make it easy to do "the right thing" and discourage "the
> wrong thing." However, if the interfaces are too
> restrictive people will work around them, negating their
> benefit, so this is a tricky balance to get right.
>
> _Designing Data-Intensive Applications_, p. 9


### Misuse is an Opportunity

> The Purpose of the System is—whatever it can be used for.
>
> —John Gall, _Systemantics_, 3rd ed. p. 73

So people aren't using your app the way you thought they
would. So what? They find it useful! Pivot away from your
original vision and build the features your users want, not
the features you first thought they'd need.

### Call things what they are

> To give something a name [strictly] on the basis of its form – this is the Method of yin.
>
> —[Shen Buhai](https://books.google.com/books?id=GId_ASbEI2YC&pg=PA69#v=onepage&q&f=false)

> You can know all the names of something, in every language, and still know absolutely nothing about the thing.
> So I refuse to learn the name of anything.
>
> —[Richard Feynman](https://www.youtube.com/watch?v=GNhlNSLQAFE)

A related idea to Kranz's Law is that [[NamesAreOnlyMnemonic]]. The "true name" of a thing is just what it _does_: no less, and no more. The names and concepts and images that we try to apply to things are sometimes convenient labels, but they have no real force, and they quickly decay in our minds into meaningless gobbledygook (via [[SemanticSatiation]]).

This is one major difference between the veteran maintainers of a system and the newcomers: the experts know the true name of every piece of code, and the only purpose of the literal identifier names is to point to the true name. Because experts know the true names of things, they sometimes use those things in ways that contradict their literal names, to the dismay of the beginners.

The best cure I can recommend for this impedance mismatch between experts and beginners is to simply name things what they are. This is almost easier done than said. It can be as simple as renaming

```ts
function buildDashboardUrl(parts: Array<string>): string {
  return parts.join("")
}
```

to

```ts
function concat(strs: Array<string>): string {
  return strs.join("")
}
```

or perhaps introducing a real `Url` class with a `toString` method, if you truly feel that's necessary.

(note that when I say "experts" and "beginners" here, I'm describing people's level of familiarity _with one particular codebase_, not their general level of programming knowledge. Expert _programmers_ know well enough to call things what they are and can prevent this problem from arising ;)

### Design Orthogonal Interfaces

In an orthogonal design, every feature has exactly one, cohesive effect. Designing interfaces this way maximizes the chance that the system will be able to adapt gracefully to new and unforeseen user needs, because user actions taken under Kranz's Law will not have undesired side effects.

### Don't Add Unnecessary Design Elements

So far I've been talking about Kranz's Law as though it only starts working once a system has been designed, built, and deployed. But it is useful to keep the law in mind when designing a system, too, to avoid adding extraneous features.

Suppose you have a list of things that you think users will want to do with your app/library/language. Kranz's Law suggests finding the _minimum_ set of features or elements that will accommodate all of those use cases, and (ideally) no other use cases. The rationale for this is that if Feature A and Feature B can both be used to fill a particular user need, then both _will_ be used. If Feature B supports _only_ that user need, and no others, then it is extraneous, and can be removed.

The suggestion to support no use cases beyond what you've intended to support curbs the tendency for every system to turn into a general-purpose programming language.

