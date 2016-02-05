EC# is a whole set of ideas, most of which are not implemented. You'll probably find it interesting to see some of the ideas that _have_ been implemented in action, by viewing my article about [LeMP](http://www.codeproject.com/Articles/995264/Avoid-tedious-coding-with-LeMP-Part). See also [C# 6 vs Enhanced C#](http://loyc.net/2014/cs-6-versus-ecs.html).

You may find my design documents interesting; I started designing EC# 1.0 some time in 2012 and then abandoned it in favor of more limited, focused improvements based on ideas from LISP, which I am calling EC# 2. Currently, the [source tree](https://github.com/qwertie/Loyc/tree/master/Doc) contains several EC# design documents:

- **EC#.cs**: Design ideas for EC# 1.0. Although I don't have time to implement all these features in the foreseeable future, I hope with community support EC# will get them all.
- **EC#2.cs**: A brief document that explains how the project changed direction and then barfs out some tentative ideas.
- **EC# for language pundits.txt**: a long, detailed overview of EC# 2 that tries to explain my thought processes and design ideas in a well-structured and accessible way.
- **EC# for normal people.txt**: an overview of EC# 2 that explains the language in terms of new features that are useful for ordinary developers.

The printer ([LNode](https://github.com/qwertie/LoycCore/wiki/Loyc-trees)-to-text) and the majority of the parser (text-to-LNodes) are complete.

Enhanced C# is the standard input (and output) language of the [LLLPG](http://www.codeproject.com/Articles/664785/A-New-Parser-Generator-for-Csharp) parser generator. There is no EC# compiler yet.
