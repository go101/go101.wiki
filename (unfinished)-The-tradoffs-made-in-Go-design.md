* Go promotes explicit ways to do something, but type implementations in Go are implicit. Implicit implementations in Go makes code design code much convenient, but sometimes this really makes some obstacles in reading code written by others.
* Go promotes "one manner to do something", but there are two variable declaration manners.
* Go promotes simplicity, but `if err != nil {...}` leads to much verboseness.
* Programming with Go channels are flexible and enjoyable, but it is so enjoyable that some Go programmers would still like using channels to implement something even if channel is not the best solution for the job.
* For consistency, Go uses `nil` as the zero values of many kinds of types, interfaces and non-interfaces. However the result of comparing nil interface and nil non-interface confuses many new gophers.
* Multi-value expressions and assignments make Go code less verbose, but also lead to [the complexity in expression evaluation order and the famous short variable declaration trap](Why Go supports multi value assignments and the influences of this decision).
* The semicolon insertion rule ease the code parser implementation and unify code styles of different Go programmers, but many Go programmers think these rules limit their freedom.
* ... (unfinished)