# Coding Guidelines

Those are some general guidelines on how to structure the code. Some issues and things will be done via `tslint`, but others need to be done manually. Those guidelines are written down here.

## Structural Guidelines

Variable declarations should be always the first in a class.

Constructors should follow directly after variable declarations.

The `ngOn*` functions should directly follow the `constructor`.

Functions, that override from inherited classes or that implement something of a interface should be marked accordingly with `@override`.

Documentation for functions use always `/* someting */` as comment-style. Comments inside the code always use `//` as comment-style.

Variable syntax is camelCase, classes and interfaces must be named with CamelCase. Use expressive names (as always) and cosistent names, this is the important part: If you have a view child `saveButton` do name related variables `saveButtonEnabled` and `saveButtonLabel` (not `label` or `buttonEnabled`). If a private member has getter or setters, the member might be prefixed with an underscore to prevent name collissions and keep the real name for the getter and setter.

## Functional Guidelines

Try to pull every bit of data you need from the according repository.

Something is a `BaseModel` if there is an according class in the server-code. Everything else (like category numbering) are objects solely handled in the client and are not stored by the server, just processed there.

You should avoid `any` in any case.

Make usage of `.find`, `.filter`, `.map`, `.includes`, `.some` and `.every`. All these can be simulated with `.forEach` but this is not the clean way to go.

You shouldn't make any http-calls from components, only repository-services should do this. If something is not a `BaseModel` it should be handled in the functional nearest `Repository`. If some of those non-`BaseModel`-classes use the same logic in more then one point, a meta-class should be used with an according meta-`Repository`. 