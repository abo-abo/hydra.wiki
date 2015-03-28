## Nesting Hydras

As you can see in [[Basics]], a hydra named `hydra-zoom` generates a function named
`hydra-zoom/body`. This function immediately be used in another hydra, just like any other function.
The only thing that you have to remember is to add `:exit t` to the appropriate head,
since only one hydra can be active at a time.

See [hydra-ox.el](https://github.com/abo-abo/hydra/blob/master/hydra-ox.el) for an example
implementation of a nested hydra.

## Order of calls to `:post` and `:body-pre` functions
Consider these two hydras:
```emacs-lisp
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

## Visiting other hydras temporarily

Here's some code for a situation where you want to visit another hydra
and return to the original hydra on hydra exit.

```emacs-lisp
(defun visit-hydra-push (fun &optional nodup &rest funs)
  "Push `(cons fun funs)' to the call stack so that `fun' is at
the top. If `nodup' is non-nil don't duplicate the function
currently on top of the stack."
  (interactive)
  (let ((e (and (eq 'exit (car visit-hydra--next))
		(pop visit-hydra--next)))
	(fs (nreverse (cons fun funs))))
    (if (and nodup
	     (eq (car fs) (car visit-hydra--next)))
	(setq fs (cdr fs)))
    (dolist (f fs)
      (push f visit-hydra--next))
    (when e
      (push 'exit visit-hydra--next))))

(defvar visit-hydra--support-on nil)

(defun visit-hydra-pre ()
  "Put this in `:pre'."
  (setq visit-hydra--support-on t))

(defun visit-hydra-post ()
  "Put this last in `:post'. This will call top of the call stack
if the hydra is exiting."
  (setq visit-hydra--support-on nil)
  (visit-hydra--call-next))

(defadvice hydra-cleanup (after visit-hydra-mark-exit activate)
  (if (and visit-hydra--support-on
	   (or (not visit-hydra--next)
	       (not (eq 'exit (car visit-hydra--next)))))
      (push 'exit visit-hydra--next)))

(defvar visit-hydra--next '())
(defun visit-hydra--call-next (&optional force)
  "foo"
  (when (eq 'exit (car visit-hydra--next))
    (pop visit-hydra--next)
    (when visit-hydra--next
      (funcall (pop visit-hydra--next)))))

(defun visit-hydra--minibuffer-exit ()
  "Call top of the visit-hydra call stack."
  (interactive)
  (unless (eq 'exit visit-hydra--next)
    (push 'exit visit-hydra--next))
  (visit-hydra--call-next))

(add-hook 'minibuffer-exit-hook 'visit-hydra--minibuffer-exit)
```

Here's an example of how to use this.

```emacs-lisp
(defhydra hydra-a (:post visit-hydra-post :pre visit-hydra-pre)
  "a"
  ("l" (visit-hydra-push 'hydra-b/body t
			 (lambda ()
			   (message "returned to a")
			   (hydra-a/body)))
   "visit hydra-b" :exit t)
  ("h" nil "exit" :exit t))

(defhydra hydra-b (:post (progn
			   (message "post b")
			   (visit-hydra-post)) :pre visit-hydra-pre)
  "b"
  ("l" (visit-hydra-push 'hydra-c/body t
			 'hydra-b/body)
   "visit hydra-c" :exit t)
  ("i" (message "nonexiting"))
  ("h" nil "exit" :exit t))

(defhydra hydra-c (:post visit-hydra-post :pre visit-hydra-pre)
  "c"
  ("h" nil "exit" :exit t))

```



