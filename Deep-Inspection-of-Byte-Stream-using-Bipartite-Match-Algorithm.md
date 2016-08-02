# Abstract
The conventional way to inspection byte streams, in particular web traffic, often uses automata (DFA/NFA) or regex, it works well when the regex is relatively "simple", when evasive techniques are used, automata is less effective.

This article propose a new way to inspect byte streams using bipartite match algorithm, effectively, the token is kept simple, the complexity of the composition of the pattern (formed using token) can be expressed in bipartite match terminology. 