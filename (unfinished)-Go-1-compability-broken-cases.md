* print map
* decap bytes returns
  https://github.com/golang/go/issues/30169  
  https://github.com/golang/go/issues/21787 (denied but still adopted in an unknown commit later)  
  https://github.com/golang/go/issues/21149  
  https://github.com/golang/go/issues/43341 (pending)
* NumMethod methods in the reflect std package  
  To be consistent with docs, ..., but not for interface methods 
  it is not bad, at least we have a simple way to check if an interface is blank