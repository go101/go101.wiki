Backwards compatibility is important to user happiness.
* php, old apps not run. Find old runtime is hard.
* Same for Java. OpenJDK8 is removed from Debian 10. OpenJDK 11 removed some libraries which are originally built in OpenJDK8, which causes much trouble for developers.

Go 1 compability broken cases
* print map
* decap bytes returns
  https://github.com/golang/go/issues/30169  
  https://github.com/golang/go/issues/21787 (denied but still adopted in an unknown commit later)  
  https://github.com/golang/go/issues/21149  
  https://github.com/golang/go/issues/43341 (pending)
* NumMethod methods in the reflect std package  
  To be consistent with docs, ..., but not for interface methods 
  it is not bad, at least we have a simple way to check if an interface is blank

Luckily, up to now, these case are trival, not severe.