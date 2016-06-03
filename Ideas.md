# Ideas
* support AbstractTrees.jl : https://github.com/Keno/AbstractTrees.jl (julia 0.5)
* autocomplete

* jupyter <-> app

* Documentation
 - initial
 - @query

```julia
text = "hello"
@query vc.label.text = text

@query frame = CGRectMake(10, 250, 300, 200)
@query vc.label.frame = frame

@query vc.label.font = UIFont(name="Helvetica", size=20)
```

 * https://www.iterm2.com/images.html
```
@query UIImage(named: "sample.png")
```



# Done v0.0.2
```julia
simulator = App("http://localhost:8080")
vc = initial(simulator)

@query vc.view.alpha = 0.5
@query vc.view.alpha = 1

@query vc.label.text = "hello"
@query vc.label.backgroundColor = UIColor.yellowColor()
@query vc.label.frame = "{{10, 150}, {300, 200}}"
@query vc.label.frame = CGRectMake(10, 250, 300, 200)
@query vc.label.font = UIFont(name: "Helvetica", size: 20)

Swifter> vc.label.text = "hello"
```