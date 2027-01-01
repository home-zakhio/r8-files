# r8-files

Sample files for viewer checks.

### geojson good

```geojson
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "name": "Point A",
        "marker-color": "#ff0000",
        "kind": "sample"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [
          10.0,
          50.0
        ]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "name": "Line B",
        "stroke": "#00aa00",
        "stroke-width": 4
      },
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [
            8,
            49
          ],
          [
            9,
            50
          ],
          [
            11,
            49.5
          ]
        ]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "name": "Polygon C",
        "fill": "#0000ff",
        "fill-opacity": 0.3
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [
              12,
              49
            ],
            [
              14,
              49
            ],
            [
              14,
              51
            ],
            [
              12,
              51
            ],
            [
              12,
              49
            ]
          ]
        ]
      }
    }
  ]
}
```

### geojson broken

```geojson
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "name": "Point A",
        "marker-color": "#ff0000",
        "kind": "sample"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [
          10.0,
          50.0
 
```

### topojson good

```topojson
{
  "type": "Topology",
  "transform": {
    "scale": [
      0.001,
      0.001
    ],
    "translate": [
      8,
      49
    ]
  },
  "objects": {
    "area": {
      "type": "Polygon",
      "arcs": [
        [
          0
        ]
      ],
      "properties": {
        "name": "Topo area"
      }
    }
  },
  "arcs": [
    [
      [
        0,
        0
      ],
      [
        3000,
        0
      ],
      [
        0,
        2000
      ],
      [
        -3000,
        0
      ],
      [
        0,
        -2000
      ]
    ]
  ]
}
```

### topojson broken

```topojson
{
  "type": "Topology",
  "transform": {
    "scale": [
      0.001,
      0.001
    ],
    "translate": [
      8,
    
```

### stl good

```stl
solid sample
facet normal 0 0 -1
 outer loop
  vertex 0 0 0
  vertex 20 20 0
  vertex 20 0 0
 endloop
endfacet
facet normal 0 0 -1
 outer loop
  vertex 0 0 0
  vertex 0 20 0
  vertex 20 20 0
 endloop
endfacet
facet normal 0 -0.874157 0.485643
 outer loop
  vertex 0 0 0
  vertex 20 0 0
  vertex 10 10 18
 endloop
endfacet
facet normal 0.874157 0 0.485643
 outer loop
  vertex 20 0 0
  vertex 20 20 0
  vertex 10 10 18
 endloop
endfacet
facet normal 0 0.874157 0.485643
 outer loop
  vertex 20 20 0
  vertex 0 20 0
  vertex 10 10 18
 endloop
endfacet
facet normal -0.874157 0 0.485643
 outer loop
  vertex 0 20 0
  vertex 0 0 0
  vertex 10 10 18
 endloop
endfacet
endsolid sample

```

### stl broken

```stl
solid sample
facet normal 0 0
not a model
```

