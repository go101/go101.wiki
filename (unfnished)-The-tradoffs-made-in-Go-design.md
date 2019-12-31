* Implicit implementations in Go makes code design code much convenient, but sometimes this really makes some obstacles in reading code written by others, and this conflicts with the "things should be explicit" general principle in Go design.
* Programming with Go channels are so fun and flexible that some Go programmers would still like to use channels to implement something even if channel is not the best solution the job.
* Go promotes simplicity, but `if err != nil {...}` causes much verboseness.
* For consistency, Go uses `nil` as the zero values of many kinds of types, interfaces and non-interfaces. However the result of comparing nil interface and nil non-interface confuses many new gophers.
* Multi-value expressions and assignments make Go code less verbose, but also lead to [the complexity in expression evaluation order and the famous short variable declaration trap](Why Go supports multi value assignments and the influences of this decision).
* The semicolon insertion rule ease the code parser implementation and unify code styles of different Go programmers, but many Go programmers think these rules limit their freedom.
* ... (unfinished)