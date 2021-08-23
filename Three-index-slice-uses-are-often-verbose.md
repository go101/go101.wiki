Yes, they are often so verbose that people are not willing to use them in the situations they should be used.

Some proposals to simplify the uses:
* https://github.com/golang/go/issues/25638
* https://github.com/golang/go/issues/38081


Two surveys:
1. https://twitter.com/go100and1/status/1316048548375322624
1. https://twitter.com/go100and1/status/1316746396909760514

The content of proposal#25638:
```
s[ : n : ]  // <=> s[ : n : n]
s[m : n : ] // <=> s[m : n : n]
s[ : : ]    // <=> s[ : len(s) : len(s)]
s[m : : ]   // <=> s[m : len(s) : len(s)]
```

The new syntax will simplify many use cases in pratice:
* https://github.com/golang/go/issues/27857: from `spix[i : i+4 : i+4]` to `spix[i : i+4 : ]`
* https://github.com/golang/go/issues/47414: from `lines[0][:len(lines[0]):len(lines[0])]` to `lines[0][::]`
* https://github.com/golang/go/issues/43341: from `tmp := bytes.TrimSuffix(b, ".go"); tmp[:len(tmp):len(tmp)]` to `bytes.TrimSuffix(b, ".go")[::]`
* https://github.com/golang/go/issues/38081: from `cfg.OrigEnv[:len(cfg.OrigEnv):len(cfg.OrigEnv)]` to `cfg.OrigEnv[::]`
* https://github.com/golang/go/issues/41239#issuecomment-688110927 from `b[:64+1:64+1]` to `b[:64+1:]`
