#### Crease pattern
```
{
	“points” -> points,
	“polygons” -> polygons,
	“creases” -> creases,
	“fractals” -> fractals,
}
```

#### Points
```
{
	name -> point,
	…
}
```

#### Polygons
```
{
	{point1, point2, …},
	…
}
```

#### Fractals
```
{
	childName -> {
		“scale” -> scale,
		“origin” -> origin,
		“parent” -> parentName
	},
	…
}
```

#### Naming
```
“(child name)-(child name)-…-(point name)” -> “{x, y, z}”
```