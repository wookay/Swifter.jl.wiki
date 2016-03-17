# Ideas to be implemented (v0.0.3)
* Documentation
 - initial
 - @query
 - autocomplete

```julia
text = "hello"
@query vc.label.text = text

frame = CGRectMake(10, 250, 300, 200)
@query vc.label.frame = frame

font = UIFont(name="Helvetica", size=20)
@query vc.label.font = font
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