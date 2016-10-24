# Commit Message

- **El summary de los commit message debe tener el número de issue (#xxx) al que están asociados los cambios que "pusheamos"**
- Los commit deben ser atómicos 
- [The seven rules of a great git commit message](http://chris.beams.io/posts/git-commit/)
  1. Separate subject from body with a blank line
  2. Limit the subject line to 50 characters
  3. Capitalize the subject line
  4. Do not end the subject line with a period
  5. Use the imperative mood in the subject line
  6. Wrap the body at 72 characters
  7. Use the body to explain what and why vs. how
- [Cómo cambiar el estado de un issues desde un commit message?](https://help.github.com/articles/closing-issues-via-commit-messages/)
- [Cómo cambiar un commit message? (ammend)](https://help.github.com/articles/changing-a-commit-message/)
- Commit Message con Summary y Body utilizando una terminal
  - Para commitear un mensaje sin body: git commit -m "mensaje ....."
  - Para commitear un mensaje con body
      1. setear un editor por default: git config --global core.editor "nano"
      2. git commit

# CHANGELOG

En la raíz de cada repositorio debe existir un archivo CHANGELOG.md que contiene las versiones del proyecto con una pequeña descripción y ordenadas en forma descendente. 

_Cabe aclarar que github tiene una sección para documentar los release pero genera las notas automáticamente por cada tag que existe en el repositorio y un tag, en los proyecto, no es necesariamente un release. Además, estas notas no pueden ser migradas a otro repositorio (en el futuro) porque no se encuentran dentro del versionado de archivos y no se pueden exportar. Es por todos estos motivos que hemos decidido utilizar el CHANGELOG.md_

- [CHANGELOG.md de ejemplo](https://github.com/fabysoliz/proyecto-template/blob/master/CHANGELOG.md)
- [Formato del CHANGELOG](http://keepachangelog.com/en/0.3.0/) (agrupar los cambios por Added, Changed, Deprecated,Removed, Fixed y Security)
- [Nomenclatura para nombre de versiones X.Y.Z-[0-9A-Za-z-]](http://semver.org/)


# Markdown

- [Guía rápida de Markdown](https://guides.github.com/features/mastering-markdown/)
- [Emoji con Markdown](http://www.webpagefx.com/tools/emoji-cheat-sheet/)
- [Markdown con sublime Text](https://github.com/revolunet/sublimetext-markdown-preview)