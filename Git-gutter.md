# Navigation among git hunks

This hydra allows navigating between git diff hunks in the buffer, and acting on them (staging, reverting, ...). It requires [git-gutter](https://github.com/syohex/emacs-git-gutter) (or [git-gutter-fringe](https://github.com/syohex/emacs-git-gutter-fringe)), which can be installed from MELPA.

```elisp
(defhydra hydra-git-gutter
  (:pre (git-gutter-mode 1))
  "
Git gutter:
  _j_: next hunk        _s_tage hunk     _q_uit
  _k_: previous hunk    _r_evert hunk    _Q_uit and deactivate git-gutter
  ^ ^                   _p_opup hunk
  _h_: first hunk
  _l_: last hunk        set start _R_evision
"
  ("j" git-gutter:next-hunk                 nil)
  ("k" git-gutter:previous-hunk             nil)
  ("h" (progn (goto-char (point-min))
              (git-gutter:next-hunk 1))     nil)
  ("l" (progn (goto-char (point-min))
              (git-gutter:previous-hunk 1)) nil)
  ("s" git-gutter:stage-hunk                nil)
  ("r" git-gutter:revert-hunk               nil)
  ("p" git-gutter:popup-hunk                nil)
  ("R" git-gutter:set-start-revision        nil)
  ("q" nil nil :color blue)
  ("Q" (progn (git-gutter-mode -1)
              ;; git-gutter-fringe doesn't seem to
              ;; clear the markup right away
              (sit-for 0.1)
              (git-gutter:clear))
   nil :color blue))
```

