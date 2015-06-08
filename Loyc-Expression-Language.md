LEL is a potential future project for giving semantics to LES. That is, unlike most programming languages which are designed as a single monolithic unit, LEL is explicitly separated into a syntax part (that's LES) and a semantics part (that's LEL).

## LeMP ##

LeMP stands for Lexical Macro Processor and has evolved into a rather separate idea from LES, LEL and even Enhanced C#. It behaves essentially like the lexical macro processor in LISP languages, but it (currently) requires you to compile the macros in advance in their own assembly using (e.g.) the plain C# compiler. As an example, here is a simple macro that converts any expression into a string at compile-time (which could be useful as part of  something larger, such as a macro that implements [`INotifyPropertyChanged`](http://msdn.microsoft.com/en-us/library/system.componentmodel.inotifypropertychanged) for you)

	[ContainsMacros]
	public partial class StandardMacros 
	{
		[LexicalMacro(@"nameof(id_or_expr)", 
		 "Converts an expression to a string (note: original formatting is not preserved)")]
		public static LNode nameof(LNode nameof, IMacroContext sink)
		{
			if (nameof.ArgCount != 1)
				return null;
			// Use the syntax of the current programming language, whatever that may be
			return F.Literal(ParsingService.Current.Print(nameof.Args[0], sink, ParsingService.Exprs));
		}
		static LNodeFactory F = new LNodeFactory(new EmptySourceFile("StandardMacros.cs"));
	}

Note: I am in the process of developing a set of standard macros so that most users will _not_ have to develop their own macros.

While developing LLLPG, I started by creating something _extremely_ simple and modest, a very simple macro language that compiles down to C#. I originally called this "micro-LEL", and I used it to bootstrap the parser generator, [LLLPG](http://www.codeproject.com/Articles/664785/A-New-Parser-Generator-for-Csharp), by enabling me to input a grammar into it. However, "micro-LEL" did not seem like an appropriate name because it is not descriptive and may not closely resemble whatever I finally create and call "LEL".

I decided to rename micro-LEL to LeMP (Lexical Macro Processor), which more correctly describes what it is: a fancy preprocessor. When I completed the Enhanced C# parser, I also used LeMP to process the EC# code. Thus LeMP was no longer a layer built on top of LES, but rather something syntax-independent. So one can refer to LeMP-on-top-of-LES as LeMP-LES and LeMP-on-top-of-EC# as LeMP-EC#. As of January 2015, "Enhanced C#" really refers to the EC# parser plus LeMP. The only people using Enhanced C# right now are those using LLLPG.

Update: I published an [article about LeMP](http://www.codeproject.com/Articles/995264/Avoid-tedious-coding-with-LeMP-Part).

## LEL ##

So that we're clear: LEL does not exist and I have not yet even designed it. But I know what I want it to be: a simple, statically typed, imperative but expression-based, extensible and democratic language.

* "Simple" means that the LEL compiler should be small (and fast) and the core language should be easy to understand for programmers that already uses C-family languages (C#, Java).
* "Statically typed" means that variables have a data type known at compile-time.
* "Extensible and democratic" means that end-users will be able to add new features to the language, distribute and use those feature easily, combine many features written by different people, and submit features for possible inclusion in future standards.
* "Imperative but expression-based" means that the core language will be designed to support imperative programming using expression trees that will facilitate a functional style. LEL will support, but not mandate, object-oriented programming. Standard compiler extensions, called "macros", will support functional features such as pattern-matching that are not part of the core language.

Originally I thought the semantics and type system of LEL would just copy EC#, so that LEL is merely a simplified syntax for EC#. But now I'm more inclined to think that it might be better to make a superior programming language that breaks free from the history of C#... well, no, then again, I have a better idea. LEL should refer to [Standard Imperative Language] (whatever that turns out to be) as incarnated in LES, plus macros to help provide a friendly notation.

That doesn't mean there won't or shouldn't be an LES-based syntax for EC#. Once EC# exists it will be easy to create a friendly LES-based syntax for it, but it should probably be given a name like "EC#/LES" that clearly suggests what it is.

Nor can I promise I won't make my own new programming language from scratch. But "Loyc Expression Language" sounds like something that should be a universal standard, not something that belongs to me personally. So if I ever create an all-new language, I'll use a different name.

It's not easy to make a language that anyone can easily modify in a standard way. In fact, I've been thinking about the problem for years without finding a satisfying solution. Therefore, my plan is to figure out how some existing extensible languages accomplish their extensibility, and copy them. In particular, I have my eye on [Nemerle](http://nemerle.org).