### Crease pattern
```
{
	“points” -> point names,
	“polygons” -> polygons,
	“creases” -> creases,
	“fractals” -> fractals,
        "type" -> type
}
```

#### Point names
```
{
	name -> point name,
	…
}
```

#### Polygons
```
{
	{point name1, point name2, …},
	…
}
```

#### Creases
```
<|
        "mountain" -> {
                {point name1, point name2},
                ...
        },
        "valley" -> {
                {point name1, point name2}
        }
|>
```

#### Fractals
```
<|
        "origin" -> point name,
        "anchors" -> <|
                "L" -> point name,
                "R" -> point
        |>,
        "scale" -> factor
|>
```

#### Type
```
"type" -> "crease_pattern"
```

### Origami
```
<|
        "points" -> points,
        "crease_pattern" -> crease pattern,
        "type" -> "origami
|>
```

#### Points
```
{
	name -> point,
	…
}
```