# VIM like browsing/action during Helm sessions

This hydra let you run certain helm actions to navigate and run actions on the items during a helm session.

```lisp
(defhydra helm-like-unite ()
  "
  ^ ^N^a^v^ ^    ^A^ction         ^H^elm
--^-^-^-^-^-^----^-^--------------^-^-^-^--------------
  ^ ^ _k_ ^ ^    _e_dit           _/_search
  _h_ ^ ^ _l_    _d_elete buffer  _?_help
  ^ ^ _j_ ^ ^    _v_iew           _t_: toggle marks
  ^ ^ ^ ^ ^ ^    _f_ollow         _i_: Cancel
  ^ ^ ^ ^ ^ ^    mark_a_ll        _p_: Only this source
                                  _{_: Enlarge window
"
  ("?" helm-help nil)
  ("<escape>" keyboard-escape-quit nil)
  ("<SPC>" helm-toggle-visible-mark "mark")
  ("a" helm-toggle-all-marks nil)
  ("e" helm-swoop-edit nil)
  ;; not sure if there's a better way to do this
  ("/" (lambda ()
          (interactive)
          (execute-kbd-macro [?\C-s])) nil)
  ("v" helm-execute-persistent-action nil)
  ("d" helm-buffer-run-kill-persistent nil)
  ("g" helm-beginning-of-buffer nil)
  ("G" helm-end-of-buffer nil)
  ("f" helm-follow-mode nil)
  ("j" helm-next-line nil)
  ("k" helm-previous-line nil)
  ("t" helm-toggle-all-marks nil)
  ("y" helm-yank-text-at-point nil)
  ("p" helm-show-all-in-this-source-only nil)
  ("P" helm-display-all-sources nil)
  ("C-e" helm-scroll-other-window nil)
  ("C-y" helm-scroll-other-window-down nil)
  ("C-d" (helm-next-line 10) nil)
  ("C-u" (helm-previous-line 10) nil)
  ("h" helm-previous-source nil)
  ("l" helm-next-source nil)
  ("}" helm-narrow-window nil)
  ("{" helm-enlarge-window nil)
  ("i" nil nil))
(define-key helm-map (kbd "<escape>") 'helm-like-unite/body)
(define-key helm-map (kbd "C-k") 'helm-like-unite/body)
(define-key helm-map (kbd "C-o") 'helm-like-unite/body)
(define-key helm-map (kbd "C-[") 'helm-like-unite/body)
```
![hydra-helm](http://i.imgur.com/Qj0IbFU.png)

# Ideas/Todo

Provide an special key which starts up a nested Hydra that deals with actions depending on which kind of helm session we have (Buffer, File, Bookmark, Command etc).