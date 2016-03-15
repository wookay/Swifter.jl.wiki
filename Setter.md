Ideas to be implemented

```julia
simulator = App("http://localhost:8080")
vc = initial(simulator)

@query vc.view.alpha = 0.5
@query vc.view.alpha = 1

@query vc.label.text = "hello"
@query vc.label.backgroundColor = UIColor.yellowColor()
@query vc.label.frame = "{{10, 50}, {300, 200}}"
```


* transform