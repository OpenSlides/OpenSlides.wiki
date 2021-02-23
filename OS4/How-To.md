Thanks for contributing the the OpenSlides wiki and developer manual!

The basic layout splits business logic documentation into two parts:
1. Within `basic functionality` general concepts are described, with a strong perspective from a user using the feature. There can be links to actions as well as this is the place feature-specific model fields are explained.
1. Within each action the specific action is described with answering the following three questions:
    1. What is the payload (including some basic checks, e.g. some value must be >0 or so)?
    1. What does this action do?
    1. What permission checks are done?

    The first two points are about code in the action service and the last point describes logic for the permission service. You can use the [[Action-Template]] to document actions.

For special actions or permission queries, extra pages can be opened.