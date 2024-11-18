With the pipe-shell-command you can call command line programs and use their output directly from within MicroEmacs.

### Pasting the Primary Selection

Here an example on how to insert the primary selection into a running GUI version of MicroEmacs (mew or mews) even if you selected Clipboard only in User Setup -> System Clipboard:

```
; to be placed in USERNAME.emf
; replace ISO-8859-15 with your prefered ISO encoding used from within ME
define-macro insert-primary-selection
  0x400 pipe-shell-command "xclip -o -selection primary | iconv -f UTF-8 -t ISO-8859-15" #l0
  insert-string #l0
!emacro

!if &not &band $system 0x01
  ; GUI - non-terminal mode
  global-bind-key "insert-primary-selection" "S-insert"
!endif
```