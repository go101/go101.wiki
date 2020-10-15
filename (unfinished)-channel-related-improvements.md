
* priority select
  * https://groups.google.com/g/golang-nuts/c/SXsgdpRK-mE/m/CT7UjJ3aBAAJ
  * https://groups.google.com/g/golang-nuts/c/ZrVIhHCrR9o
  * https://groups.google.com/g/golang-nuts/c/lEKehHH7kZY/m/SRmCtXDZAAAJ
* lock-and-check channel by channel in selectgo instead of locking all then checking all
  * https://github.com/golang/go/issues/41948
  * https://go-review.googlesource.com/c/go/+/7570
* sends on closed channel don't panic if the supposed ok destination values present
  * https://github.com/golang/go/issues/21985
  * https://github.com/golang/go/issues/28017
* clone and splice
  * https://github.com/golang/go/issues/26282