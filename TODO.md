Here a list of possible additions and improvements

- mouse support terminal
- OSC52 clipboard support in terminal
- focus support of ME recognizing loss of focus
- adding py-doc macro from contribs to core
- insert-primary-selection - S-Insert to contribs with documentation
- insert-secondary-selection- C-S-Insert - in the same way

Here a list of BUGS and issues

- abbreviation expansion not enabled in hk-fhook for Python and R (DONE)
- r-format, r-lint and r-exec should check for file-hook before doing it
- fix initial mec FILENAME after installation not entering setup
- edit user file not default in setup?

### OSC52 - Terminal Copy and Paste 

- [background](https://www.reddit.com/r/vim/comments/k1ydpn/a_guide_on_how_to_copy_text_from_anywhere/?rdt=53795)
- [osc tool](https://github.com/theimpostor/osc)

### UTF-8 - uemacs

__Here a collection of links to bring UTF-8 somehow into ME:__

> Uemacs 2005-2012 code Shifting from 7bit (Latin 1) to UTF8 encodings

- [Torvalds uemacs test file](https://github.com/torvalds/uemacs/blob/master/UTF-8-demo.txt)
- [Torvalds uemacs 2005](https://github.com/torvalds/uemacs/commit/f313bcf64a798d1b461f10c51227c94dbcff1225)
- [Torvalds uemacs 2012](https://github.com/torvalds/uemacs/commit/0e9fc2be15b0926dfee08846c906cd3b2668878a)
- [Torvalds uemacs 2012](https://github.com/torvalds/uemacs/commit/cee00b0efb86c583a10f478a1d7d5b4b5a530a88)
- [Torvalds uemacs 2012](https://github.com/torvalds/uemacs/commit/8899ed4e1f076d6f3c400731992210513bb629d3)

### UTF-8 - libiconv

> Workaround reading and writing UTF-8 but working with 8bit encodings

> Read UTF-8, edit it as ISO8859-15 or Windows CP1252 and then save it back as UTF-8:

- [Perplexity example 1](https://www.perplexity.ai/search/how-can-i-use-the-libiconv-lib-sdyF_jwKRym2bx1QXhlSRQ)
- [Perplexity example 2](https://www.perplexity.ai/search/can-you-give-me-a-little-bit-o-zyWR77e6R92JZbSKivXJ5g)

Libraries: [uchardet for encoding detection](https://www.freedesktop.org/wiki/Software/uchardet/) and [libiconv for encoding conversion](https://www.gnu.org/software/libiconv/)

### UTF-8 - other libs

- [utf8.h](https://github.com/sheredom/utf8.h)
- [anyascii](https://github.com/anyascii/anyascii?tab=readme-ov-file)
- [tutf8e](https://github.com/nigels-com/tutf8e/tree/master)
- [luit](https://en.wikipedia.org/wiki/Luit)