Snow supports the idea of a `series`, a collection of post. This works by defining a series in the header of the markdown file.
```
---
series:
    id: 098765
    current: 3
    part: All about Snow Part 1
    part: All about Snow Part 2
    part: All about Snow Part 3
---
```
## id

This is the id of the series, used to identify a group of series. If you have a 3 part series, this is used to identify all 3 parts and group them together. 

This could be a number, a string. So long as its unique per series. 

## current

Using the example above, current identifies current post in the series. The value should be the index value, with the index starting at 1. (**This is NOT a 0 based index**)

e.g
```
---
series:
    id: 098765
    current: 3
    part: All about Snow Part 1
    part: All about Snow Part 2
    part: All about Snow Part 3
---
```

This example shows the current post is Part 3 of 3, by specifying the index as 3.

e.g 2
```
---
series:
    id: 098765
    current: 1
    part: All about Snow Part 1
    part: All about Snow Part 2
    part: All about Snow Part 3
---
```

This example is part 1 of the 3 post series, by specifying the index 1. 

## part

## Generated output

## What happens if I added more parts?