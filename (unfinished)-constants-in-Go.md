f0 and g0 both compile.

```Go
  func f0() int {
    return int((float32(0.02) - float32(0.01)) * 100)
  }

  func g0() int {
    return int((float64(0.02) - float64(0.01)) * 100)
  }
```

f1 compiles, g1 doesn't.

```Go
  func f1() int {
    return int((float32(0.03) - float32(0.02)) * 100)
  }

  func g1() int {
    return int((float64(0.03) - float64(0.02)) * 100)
  }
```

f2 fails to compile, g2 compiles.

```Go
  func f2() int {
    return int((float32(0.06) - float32(0.01)) * 100)
  }

  func g2() int {
    return int((float64(0.06) - float64(0.01)) * 100)
  }
```