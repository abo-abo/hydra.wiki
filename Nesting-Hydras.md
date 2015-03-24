## Nesting Hydras

As you can see in [[Basics]], a hydra named `hydra-zoom` generates a function named
`hydra-zoom/body`. This function immediately be used in another hydra, just like any other function.
The only thing that you have to remember is to add `:exit t` to the appropriate head,
since only one hydra can be active at a time.

See [hydra-ox.el](https://github.com/abo-abo/hydra/blob/master/hydra-ox.el) for an example
implementation of a nested hydra.

## Order of calls to `:post` and `:body-pre` functions
Consider these two hydras:
```
(defhydra test-a (:hint nil :post (message "post a"))
  "a"
  ("q" test-b/body "to b" :exit t))

(defhydra test-b (:hint nil :body-pre (message "pre b"))
  "b"
  ("q" nil "exit" :exit t))
```
Hitting key `q` from hydra `test-a` prints these messages:
```
pre-b
post a
```

That is, the new hydra's `:body-pre` is called before the old hydra's
`:post` is called.

See [Issue #89](https://github.com/abo-abo/hydra/issues/89) for a solution if this ordering is causing troubles.
