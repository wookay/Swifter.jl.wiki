```julia
simulator = App("http://localhost:8000")
vc = initial(simulator)

@query vc.view.alpha = 0.5
@query vc.view.alpha = 1

@query vc.label.text = "hello"
@query vc.label.backgroundColor = UIColor.yellowColor()

@query vc.label.view.frame = CGRectMake(0, 0, 320, 568)
@query vc.label.view.frame = "{{0, 0}, {320, 568}}"

rect =  @query vc.label.frame
rect.size.width = 100
@query vc.label.frame = rect
```