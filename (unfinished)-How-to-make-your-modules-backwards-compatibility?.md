Go modules requires compatibility, but now there is not a way to enforce this.

https://blog.golang.org/versioning-proposal

* Exported names can't be changed
* Exported method sets can't shrink
* Exported field set can't shrink
* ...

* methods change (add/remove/sig-change) might affect implementation relations, so ...

ref: https://blog.merovius.de/2015/07/29/backwards-compatibility-in-go.html (missing remove subpackages)