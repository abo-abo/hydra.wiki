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
(defhydra hydra-page (ctl-x-map "" :pre (widen))
  "page"
  ("]" forward-page "next")
  ("[" backward-page "prev")
  ("n" narrow-to-page "narrow" :bind nil :exit t))
```

### Goto Line
Enhanced goto-line command:
 * Temporarily show line-numbers while the hydra is active
 * Use `m` to set the mark and `g` to jump to another line, i.e. to mark a range of lines by number.
 * Note that prefix arguments work, for example: 
     *  `M-g 50 RET`  -- go to line 50
     *  `5 5 g` -- jump ahead to line 55
     *  `m` -- set the mark
     *  `6 5 g` -- extend the marked region to line 65
     *  `M-w` -- save the region to the kill-ring and exit the hydra

``` lisp
(defhydra hydra-goto-line (goto-map ""
                           :pre (linum-mode 1)
                           :post (linum-mode -1))
  "goto-line"
  ("g" goto-line "go")
  ("m" set-mark-command "mark" :bind nil)
  ("q" nil "quit"))
```

### Moving Text
Simple hydra to move current line (or region, if there is one) up and down. Requires [`move-text.el`](http://www.emacswiki.org/emacs/move-text.el), which can be installed from MELPA.

``` lisp
(defhydra hydra-move-text ()
  "Move text"
  ("u" move-text-up "up")
  ("d" move-text-down "down"))
```