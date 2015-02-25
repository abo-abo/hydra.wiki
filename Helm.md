# VIM like browsing/action during Helm sessions

This hydra let you run certain helm actions to navigate and run actions on the items during a helm session.

```lisp
(defhydra helm-like-unite ()
  "
 _J_: Next section    mark_a_ll  _e_dit   _v_iew
 _K_: Prev section   _/_search   _?_help  _f_ollow
 _t_,_T_: Scroll other window  _d_elete buffer
"
  ("?" helm-help nil)
  ("<escape>" keyboard-escape-quit nil)
  ("<SPC>" helm-toggle-visible-mark "mark")
  ("a" helm-toggle-all-marks nil)
  ("e" helm-swoop-edit nil)
  ;; not sure if there's a better way to do this
  ("/" (lambda ()
          (interactive)
          (execute-kbd-macro [?\C-s]))
   nil)
  ("v" helm-execute-persistent-action nil)
  ("d" helm-buffer-run-kill-persistent nil);; Only for buffer helms
  ("g" helm-beginning-of-buffer nil)
  ("G" helm-end-of-buffer nil)
  ("j" helm-next-line nil)
  ("f" helm-follow-mode nil)
  ("k" helm-previous-line nil)
  ("t" helm-scroll-other-window nil)
  ("T" helm-scroll-other-window-down nil)
  ("C-d" (helm-next-line 10) nil);;FIXME, I work badly with follow mode
  ("C-u" (helm-pr vious-line 10) nil)
  ("J" helm-next-source nil) ; No need for JOIN
  ("K" helm-previous-source nil)
  ("}" helm-next-source nil)
  ("{" helm-previous-source nil)
  ("C-o" helm-next-source nil)
  ("i" nil "cancel"))
(define-key helm-map (kbd "<escape>") 'helm-like-unite/body)
(define-key helm-map (kbd "C-k") 'helm-like-unite/body)
(define-key helm-map (kbd "C-o") 'helm-like-unite/body)
```