# Visual Scene Maker - Developers manual

## Setting up the development environment

TODO

## Compiling and running

TODO

## Writing an Extension for Visual Scene Maker

TODO

## Maintaining the Documentation

We maintain the documentation of Visual Scene Maker through Wiki pages of the main code repository (<https://github.com/SceneMaker/VisualSceneMaker/wiki>).

The documentation language is hence MarkDown: <https://daringfireball.net/projects/markdown/syntax>

The suggested way for adding significant contributions (text, images, and other binary stuff) to the documentation is by cloning the wiki on your local computer, editing everything locally, and the commit/push back to the repository.

    git clone https://github.com/SceneMaker/VisualSceneMaker.wiki.git
    cd VisualSceneMaker.wiki
    mkdir images # if needed
    ... edit your stuff, add images
    git pull
    git add images newpage.md
    git commit -m 'added tons of docs'
    git push

The suggested tool for editing MarkDown is Visual Studio Code (<https://code.visualstudio.com/>) plus the markdownlint extension (<https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint>).
