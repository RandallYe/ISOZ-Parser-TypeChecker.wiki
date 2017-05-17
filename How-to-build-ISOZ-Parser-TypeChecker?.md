- Build with Cabal sandbox
```
$ cabal sandbox init
$ cabal install --only-dependencies
$ cabal build
```

- Run test cases (need hspec)
```
$ cabal install hspec
$ cabal test
```