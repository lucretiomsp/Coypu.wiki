Welcome to the Coypu wiki!

## Installation

To have Coypu working in your Pharo image, follow the next steps:

1. Download a new Pharo image. _(At the moment of this writing, Coypu was tested in Pharo 11, 12 and 13.)_

2. Load the project in your image using Metacello, copy and execute in a Playground this installation script:

```Smalltalk
Metacello new
    baseline: 'Coypu';
    repository: 'github://lucretiomsp/coypu:master';
    load
```
