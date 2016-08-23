Assume we have a rect

```html
<g id="square">
   <rect x="x" y="y" height="h" width="w"/>
</g>
```

Assume we want to scale this rect by the dimensions dx,dy

```html
<use xl:ref="#square" transform="scale(dx,dy)" />
```

We get the following problem: By scaling the Object, we scale its coordinate System as well.
So we have to translate it to keep its coordinates while increasing height and width.

For rects there will be 8 Points to scale as seen on the rect from Google docs: 

![rect](/uploads/208bdfb9082d16f53ca28238d622fa5a/rect.PNG)

So we will have 8 Positions called: 
Topleft, Top, Topright, Right, Bottomright, Bottom, Bottomleft and Left

It is important when scaling that certain coordinates are unchanged:
- Topleft: Bottomright coordinates are not changed when scaling
- Top: All Bottom Coordinates are not changed
- Topright: Bottomleft coordinates are not changed when scaling
- Right: All Left Coordinates are not changed
- Bottomright: Topleft coordinates are not changed when scaling
- Bottom: All Top Coordinates are not changed
- Top: All Bottom Coordinates are not changed
- Bottomleft: Topright coordinates are not changed when scaling
- Left: All Right Coordinates are not changed

## Transformation
Bottomright, Right and Bottom: 

```html
<use xl:ref="#square" transform="translate(-x*(dx-1),-y*(dy-1)) , scale(dx,dy)" />
```

Topleft,Top,Left

```html
<use xl:ref="#square" transform="translate((-x-w)*(dx-1),(-y-h)*(dy-1)) , scale(dx,dy)" />
```

Topright

```html
<use xl:ref="#square" transform="translate((-x)*(dx-1),(-y-h)*(dy-1)) , scale(dx,dy)" />
```

Bottomleft

```html
<use xl:ref="#square" transform="translate((-x-w)*(dx-1),(-y)*(dy-1)) , scale(dx,dy)" />
```

We can use those results to develop a more general formula:
```html
<use xl:ref="#square" transform="translate((-x-w')*(dx-1),(-y-h')*(dy-1)) , scale(dx,dy)" />
```

where 
w' = w , For Topleft,left and Bottomleft or all left spots

   = 0, else 

h' = h , For Topleft,Top a Topright or all top spots

   = 0, else 
