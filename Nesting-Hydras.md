## Nesting Hydras

As you can see in [[Basics]], a hydra named `hydra-zoom` generates a function named
`hydra-zoom/body`. This function immediately be used in another hydra, just like any other function.
The only thing that you have to remember is to add `:exit t` to the appropriate head,
since only one hydra can be active at a time.

See [hydra-ox.el](https://github.com/abo-abo/hydra/blob/master/hydra-ox.el) for an example
implementation of a nested hydra.
