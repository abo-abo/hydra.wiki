### Yank
Repeatable yank(-pop) command, with an option to switch to a list view using `helm` or `browse-kill-ring`.

``` lisp
(defhydra hydra-yank-pop ()
  "yank"
  ("C-y" yank nil)
  ("M-y" yank-pop nil)
  ("y" (yank-pop 1) "next")
  ("Y" (yank-pop -1) "prev")
  ("l" helm-show-kill-ring "list" :color blue))   ; or browse-kill-ring
(global-set-key (kbd "M-y") #'hydra-yank-pop/yank-pop)
(global-set-key (kbd "C-y") #'hydra-yank-pop/yank)
```

### Page navigation
Repeatable page navigation commands, handy for large files with page delimiters. 

``` lisp
(defhydra hydra-page (:bind (lambda (key cmd) (define-key ctl-x-map key cmd))
                      :pre (widen))
  "page"
  ("]" forward-page "next")
  ("[" backward-page "prev")
  ("n" narrow-to-page "narrow" :bind nil :exit t))
```