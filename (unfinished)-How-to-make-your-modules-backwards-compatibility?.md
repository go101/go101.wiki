Go modules requires compatibility, but now there is not a way to enforce this.

https://blog.golang.org/versioning-proposal

* Exported names can't be changed
* Exported method sets can't shrink
* Exported field set can't shrink
* ...

* methods change (add/remove/sig-change) might affect implementation relations, so ...
  * https://github.com/golang/go/issues/45357
  * https://github.com/golang/go/issues/45349

ref: 
* https://github.com/golang/go/issues/34600 
* https://go.googlesource.com/exp/+/master/apidiff/README.md https://github.com/golang/exp/tree/master/apidiff
* https://github.com/golang/go/issues/45420
* https://blog.merovius.de/2015/07/29/backwards-compatibility-in-go.html (missing remove subpackages)
* https://github.com/adonovan/spaghetti