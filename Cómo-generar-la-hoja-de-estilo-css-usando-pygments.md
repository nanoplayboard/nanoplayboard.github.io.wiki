1) Instalar `pygments`.

```
pip install pygments
```

2) Una vez instalado con el siguiente comando podemos ver la lista de estilos que podemos usar:

```
pygmentize -L
```

Algunos de los estilos disponibles son:

* manni:
    A colorful style, inspired by the terminal highlighting style.
* igor:
    Pygments version of the official colors for Igor Pro procedures.
* lovelace:
    The style used in Lovelace interactive learning environment. Tries to avoid the "angry fruit salad" effect with desaturated and dim colours.
* xcode:
    Style similar to the Xcode default colouring theme.
* vim:
    Styles somewhat like vim 7.0
* autumn:
    A colorful style, inspired by the terminal highlighting style.
* vs:
* rrt:
    Minimalistic "rrt" theme, based on Zap and Emacs defaults.
* native:
    Pygments version of the "native" vim theme.
* perldoc:
    Style similar to the style used in the perldoc code blocks.
* borland:
    Style similar to the style used in the borland IDEs.
* tango:
    The Crunchy default Style inspired from the color palette from the Tango Icon Theme Guidelines.
* emacs:
    The default style (inspired by Emacs 22).
* friendly:
    A modern style based on the VIM pyte theme.
* monokai:
    This style mimics the Monokai color scheme.
* paraiso-dark: 
* colorful:
    A colorful style, inspired by CodeRay.
* murphy:
    Murphy's style from CodeRay.
* bw:  
* pastie:
    Style similar to the pastie default style.
* algol_nu:
* paraiso-light:
* trac:
    Port of the default trac highlighter design.
* default:
    The default style (inspired by Emacs 22).
* algol:
* fruity:
    Pygments version of the "native" vim theme.

3) Seleccionamos un estilo, en nuestro caso será `friendly` y generamos el archivo css:

```
pygmentize -S friendly -f html > pygments.css
```

4) Añadimos el archivo css generado en nuestra plantilla html.

```
<link rel="stylesheet" type="text/css" href="/path/to/pygments.css">
```


Referencias:
* http://jakoblaegdsmand.com/en/blog/rouge-railscasts-theme-in-css/
* http://www.codehops.com/2016/01/31/highlight-code-snippets-with-rouge-in-jekyll-3.html

