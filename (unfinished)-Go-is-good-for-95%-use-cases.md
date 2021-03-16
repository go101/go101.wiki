    * imperfections in Go / some senarios where no safe ways to let Go perform the same efficiency as C.
    * []string -> []interface{}. (generally clean but sometimes verbose)
    * make unnecessary reset elements (generally efficient, but sometimes not. The make way is also verbose.)
       * make will reset new allocated elements, but sometimes this is unnecessary.
       * insert slice into slice, no efficient ways
    * three-index subslice form is verbose.
    * embedding rule is complicated.
    * insert slice into another is hard to be in the most effcient way
    * fmt.Printf("abc %T", anArray), need
      * fmt.Printf("abc %T", fmt.Sprintf("%T", anArrayPtr)[1:]), or
      * fmt.Printf("abc %T", reflect.TypeOf(anArrayPtr).Elem().String())
    * the GOGC way is not perfect, especially for some programs
    * no ways to control stack size of a specified goroutine, stack grow is inefficient
    * so many details in rules, so that descriptions can be made inaccurately easily.
    * []T -> []MyT, inconvenient
    * some inefficency and verbose in using channel operations,
      * french proposal
      * random is not always good
    * for range a channel, to get a the data sequence id, you must use a new extra
      channel chan MyData{id int; realData T}, inefficient
    * often hard to reach the simplest form: https://github.com/golang/go/issues/44578#issuecomment-799872333
    * ...