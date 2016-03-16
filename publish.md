# PkgDev
http://docs.julialang.org/en/latest/manual/packages/

```
julia> PkgDev.tag("Swifter")
INFO: Tagging Swifter v0.0.2
INFO: Committing METADATA for Swifter

julia> PkgDev.publish()
```

# pod
```
pod spec lint --verbose AppConsole.podspec
pod trunk register email 'WooKyoung Noh' --description='MacBook Pro (Retina, 13-inch, Early 2015)'
pod trunk push AppConsole.podspec
```