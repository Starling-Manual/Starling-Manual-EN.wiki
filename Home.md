# How to add a new translation

Each language gets its own project, with the last two letters containing the ISO-code of the respective language. For example:

* `Starling-Manual-EN` — English
* `Starling-Manual-DE` — German
* `Starling-Manual-KO` — Korean

The main translator of a language has full rights to access the respective repository, and he can add new members as he sees fit.

Translators should clone the respective repository on their system and simply edit the AsciiDoc files. For instructions about how to set up AsciiDoctor, see [here](http://asciidoctor.org/docs/install-toolchain/) and [here](https://github.com/Starling-Manual/Starling-Manual-EN/blob/master/BUILD.md).

* For macOS, there are even more detailed instructions here: [AsciiDoctor on macOS](http://asciidoctor.org/docs/install-asciidoctor-osx/) (Personally, I recommend the _Homebrew Procedure_.)

Whenever some parts of the translations are ready, you can commit the changes to the repository; when you also `git push` your changes to the server, this will trigger a new build on the Gamua server. The compiled HTML and PDF files will appear with about 15 minutes delay on the `manual.starling-framework.org` website in a subfolder named like the ISO-code of the language. E.g.

* `http://manual.starling-framework.org/en` — English  
* `http://manual.starling-framework.org/de` — German
* `http://manual.starling-framework.org/ko` — Korean

## Give yourself some credit

Open up the file `src/index.adoc` and add an attribute like the following right above the `doctype`:

    :revremark: Translated by Reginald Barclay 

Where "Reginald Barclay" should be replaced by your name, of course. ;-)
