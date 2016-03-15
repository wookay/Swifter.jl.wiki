Ideas to be implemented

```julia
simulator = App("http://localhost:8080")
vc = initial(simulator)

@query vc.view.alpha = 0.5
@query vc.view.alpha = 1

@query vc.label.text = "hello"
@query vc.label.backgroundColor = UIColor.yellowColor()

@query vc.label.frame = CGRectMake(0, 50, 200, 50)
@query vc.label.frame = "{{0, 200}, {200, 50}}"

rect =  @query vc.label.frame
rect.size.width = 100
@query vc.label.frame = rect
```