Welcome to the emacs-module-go-base64 wiki!



Following is faster and has same function...🤔

```emacs-lisp
(defun e/base64-encode (string)
  (base64-encode-string (encode-coding-string string 'raw-text)))

(defun e/base64-decode (string)
  (ignore-errors
    (string-as-multibyte (base64-decode-string string))))
```