# Bookmarks using breadcrumb

This hydra exposes some useful [breadcrumb](https://github.com/pheaver/breadcrumb) commands. Breadcrumb is a proper bookmark implementation for emacs with file local and global persistent bookmarks and the ability to quickly cycle through them.

```elisp
(defhydra hydra-breadcrumb
  (:exit t)
  "breadcrumb"
  ("<down>" bc-next "next" :exit nil)
  ("<up>" bc-previous "prev" :exit nil)
  ("S-<down>" bc-local-next "local next" :exit nil)
  ("S-<up>" bc-local-previous "local prev" :exit nil)
  ("l" bc-list "list")
  ("s" bc-set "set")
  ("c" bc-clear "clear")
  ("q" nil "exit"))
```
