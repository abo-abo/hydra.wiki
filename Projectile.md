# Projectile

- [`projectile`](https://github.com/bbatsov/projectile)
- [`ibuffer-projectile`](https://github.com/purcell/ibuffer-projectile)
- [`ag`](https://github.com/Wilfred/ag.el)
- [`ggtags`](https://github.com/leoliu/ggtags)

```el
(defhydra hydra-projectile-other-window (:color teal)
  "projectile-other-window"
  ("f"  projectile-find-file-other-window        "file")
  ("g"  projectile-find-file-dwim-other-window   "file dwim")
  ("d"  projectile-find-dir-other-window         "dir")
  ("b"  projectile-switch-to-buffer-other-window "buffer")
  ("q"  nil                                      "cancel" :color blue))

(defhydra hydra-projectile (:color teal)
  "
     PROJECTILE: %(projectile-project-root)

     Find File            Search/Tags          Buffers                Cache
------------------------------------------------------------------------------------------
_s-f_: file            _a_: ag                _i_: Ibuffer           _c_: cache clear
 _ff_: file dwim       _g_: update gtags      _b_: switch to buffer  _x_: remove known project
 _fd_: file curr dir   _o_: multi-occur     _s-k_: Kill all buffers  _X_: cleanup non-existing
  _r_: recent file                                               ^^^^_z_: cache current
  _d_: dir

"
  ("a"   projectile-ag                      nil)
  ("b"   projectile-switch-to-buffer        nil)
  ("c"   projectile-invalidate-cache        nil)
  ("d"   projectile-find-dir                nil)
  ("s-f" projectile-find-file               nil)
  ("ff"  projectile-find-file-dwim          nil)
  ("fd"  projectile-find-file-in-directory  nil)
  ("g"   ggtags-update-tags                 nil)
  ("s-g" ggtags-update-tags                 nil)
  ("i"   projectile-ibuffer                 nil)
  ("K"   projectile-kill-buffers            nil)
  ("s-k" projectile-kill-buffers            nil)
  ("m"   projectile-multi-occur             nil)
  ("o"   projectile-multi-occur             nil)
  ("s-p" projectile-switch-project          "switch project")
  ("p"   projectile-switch-project          nil)
  ("s"   projectile-switch-project          nil)
  ("r"   projectile-recentf                 nil)
  ("x"   projectile-remove-known-project    nil)
  ("X"   projectile-cleanup-known-projects  nil)
  ("z"   projectile-cache-current-file      nil)
  ("`"   hydra-projectile-other-window/body "other window")
  ("q"   nil                                "cancel" :color blue))
```

*Note: You can learn about the use of `^` for clean indentation in the `defhydra` code from [here](https://github.com/abo-abo/hydra/issues/49). The `^` character is replaced with `""` string (empty string) in [hydra.el](https://github.com/abo-abo/hydra/blob/989ed9555c071a42758c61da3f7544da3f32a20e/hydra.el#L442). That allows for visually pleasing aligned text in the hydra code as well as in the rendered hint window.*

### Outcome
![hydra-projectile](http://i.imgur.com/zmVyRmn.png)