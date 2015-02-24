```elisp
(bind-key
 "C-x SPC"
 (defhydra rectangle-operations (:body-pre (rectangle-mark-mode 1)
                                 :foreign-keys run
                                 :post (deactivate-mark))
   "
  rectangle operations

  arrow keys: extend region

  f:          fill (replace) with input string
  a:          align by input regexp

"
   ("<left>"   backward-char nil)
   ("<right>"  forward-char  nil)
   ("<up>"     previous-line nil)
   ("<down>"   next-line     nil)
   ("SPC"      rectangle-mark-mode    "mark")
   ("d"        kill-rectangle         "delete")
   ("c"        copy-rectangle-as-kill "copy")
   ("y"        yank-rectangle         "yank")
   ("f"        string-rectangle       "fill")
   ("s"        open-rectangle         "shift")
   ("a"        align-regexp           "align")
   ("C-/"      undo                   "undo")
   ("<escape>" nil)))
```

If you like cute stuff:

```elisp
(defhydra hydra-rectangle (:body-pre (rectangle-mark-mode 1)
                           :color pink
                           :post (deactivate-mark))
  "
  ^_k_^     _d_elete    _s_tring     |\\     _,,,--,,_
_h_   _l_   _o_k        _y_ank       /,`.-'`'   ._  \-;;,_
  ^_j_^     _n_ew-copy  _r_eset     |,4-  ) )_   .;.(  `'-'
^^^^        _e_xchange  _u_ndo     '---''(_/._)-'(_\_)
^^^^        ^ ^         _p_aste
"
  ("h" backward-char nil)
  ("l" forward-char nil)
  ("k" previous-line nil)
  ("j" next-line nil)
  ("e" exchange-point-and-mark nil)
  ("n" copy-rectangle-as-kill nil)
  ("d" delete-rectangle nil)
  ("r" (if (region-active-p)
           (deactivate-mark)
         (rectangle-mark-mode 1)) nil)
  ("y" yank-rectangle nil)
  ("u" undo nil)
  ("s" string-rectangle nil)
  ("p" kill-rectangle nil)
  ("o" nil nil))
(global-set-key (kbd "C-x SPC") 'hydra-rectangle/body)
```
![hydra-rectangle](http://oremacs.com/download/hydra-rectangle.png)