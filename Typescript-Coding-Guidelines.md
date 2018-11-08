# Coding Guidelines

Those are some general guidelines on how to structure the code. Some issues and things will be done via `tslint`, but others need to be done manually. Those guidelines are written down here.

## Structural Guidelines

Variable declarations should be always the first in a class.

Constructors should follow directly after variable declarations.

The `ngOn*` functions should directly follow the `constructor`.

Functions, that override from inherited classes or that implement something of a interface should be marked accordingly.

Documentation for functions use alwas `/* someting */` as comment-style. Comments inside the code always use `//` as comment-style.

## Functional Guidelines

Try to pull every bit of data you need from the according repository.

Something is a `BaseModel` if there is an according class in the server-code. Everything else (like category numbering) are objects solely handled in the client and are not stored by the server, just processed there.

You should avoid `any` in any case.