## LeMP: Lexical Macro Processor ##

**Update**: I wrote an article about [LeMP integrated with C#](http://www.codeproject.com/Articles/995264/Avoid-tedious-coding-with-LeMP-Part). Worth a read!

LeMP has evolved into a rather separate idea from [LES](https://github.com/qwertie/LoycCore/wiki/Loyc-Expression-Syntax) and Enhanced C#. It behaves essentially like the lexical macro processor in LISP languages, but it (currently) requires you to compile the macros in advance in their own assembly using (e.g.) the plain C# compiler. As an example, here is a simple macro that converts any expression into a string at compile-time (which could be useful as part of  something larger, such as a macro that implements [`INotifyPropertyChanged`](http://msdn.microsoft.com/en-us/library/system.componentmodel.inotifypropertychanged) for you)

	[ContainsMacros]
	public partial class StandardMacros 
	{
		[LexicalMacro(@"stringify(id_or_expr)", 
		 "Converts an expression to a string (note: original formatting is not preserved)")]
		public static LNode stringify(LNode node, IMacroContext sink)
		{
			if (node.ArgCount != 1)
				return null;
			// Use the syntax of the current programming language, whatever that may be
			return F.Literal(ParsingService.Current.Print(node.Args[0], sink, ParsingService.Exprs));
		}
		static LNodeFactory F = new LNodeFactory(new EmptySourceFile("StandardMacros.cs"));
	}

Note: I am in the process of developing a set of standard macros so that most users will _not_ have to develop their own macros.

While developing LLLPG, I started by creating something _extremely_ simple and modest, a very simple macro language that compiles down to C#. I originally called this "micro-LEL", and I used it to bootstrap the parser generator, [LLLPG](http://www.codeproject.com/Articles/664785/A-New-Parser-Generator-for-Csharp), by enabling me to input a grammar into it. However, "micro-LEL" did not seem like an appropriate name because it is not descriptive and may not closely resemble whatever I finally create and call "LEL".

I decided to rename micro-LEL to LeMP (Lexical Macro Processor), which more correctly describes what it is: a fancy preprocessor. When I completed the Enhanced C# parser, I also used LeMP to process the EC# code. Thus LeMP was no longer a layer built on top of LES, but rather something syntax-independent. So one can refer to LeMP-on-top-of-LES as LeMP-LES and LeMP-on-top-of-EC# as LeMP-EC#. As of January 2015, "Enhanced C#" really refers to the EC# parser plus LeMP. The only people using Enhanced C# right now are those using LLLPG.

