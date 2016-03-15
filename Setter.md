Ideas to be implemented

```julia
simulator = App("http://localhost:8080")
vc = initial(simulator)

@query vc.view.alpha = 0.5
@query vc.view.alpha = 1

@query vc.label.text = "hello"
@query vc.label.backgroundColor = UIColor.cyanColor()
@query vc.label.frame = "{{13, 100}, {300, 81}}"
```


* transform