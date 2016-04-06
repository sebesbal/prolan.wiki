In nutshell, Prolan is a Turing machine simulator. In detail, it's an IDE, wich you can simulate
- Formal Grammars
- [Non-deterministic] Finite Automatons
- [Non-deterministic] Pushdown Automatons
- [Non-deterministic] Turing Machines

To design these machines you can use an easy C like language (ANECL). It's much more convenient to write a little structured programm with conditionals, loops and functions, than directly design the machine's states and transitions (although, with Prolan you can do the latter too). In general, Prolan takes your code, translates it to an accurate mathematical description, then "run it". If your program is deterministic, the result will be a list of "machine states" (or "instantaneous description"). In non-deterministic cases the run can be a tree of ID's.

You can design formal grammars with ANECL or just fill out a form. The result of the run will be the derivations and the accepted language.

Prolan also handles:
- Lindenmayer systems
- Matrix Grammars
- Programmed Formal Grammars

In fact, programmed formal grammar was the initial topic of Prolan. It's a very simple and nice mathematical structure, basically it's a compound of a  formal grammar and a finite automaton. I didn't find anything about this on the Net in English. You can figure out on yourself from the samples, or read my Bsc thesis attached to the application (it's in Hungarian, but there is a lot of stuff on the Net to learn Hungarian...).