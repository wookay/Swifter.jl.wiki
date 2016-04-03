# PkgDev
http://docs.julialang.org/en/latest/manual/packages/

```
julia> PkgDev.tag("Swifter")
INFO: Tagging Swifter v0.0.2
INFO: Committing METADATA for Swifter

julia> PkgDev.publish()
```


```
git tag
git tag -a v0.0.2 -m "v0.0.2"
git tag -d v0.0.2
git push origin :refs/tags/v0.0.2
```

# pod
```
pod spec lint --verbose --allow-warnings AppConsole.podspec
pod trunk register email 'WooKyoung Noh' --description='MacBook Pro (Retina, 13-inch, Early 2015)'
pod trunk push --allow-warnings AppConsole.podspec
```