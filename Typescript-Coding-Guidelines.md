Those are some general guidelines on how to structure the code. Some issues and things will be done via `tslint`, but others need to be done manually. Those guidelines are written down here.

Variable declarations should be always the first in a class.

Constructors should follow directly after Variable declarations.

The `ngOn*` functions should directly follow the `constructor`.

Functions, that Override from inherited classes or that implement something of a Interface should be marked accordingly.