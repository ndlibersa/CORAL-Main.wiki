# Translation of ERMS CORAL
All modules of this ERMS can be translated with the tool **GNU gettext** to continue with the use of free software. **GNU gettext** use _internationalization_ and _localization_ to display adapted information to the language required for the user.
The _internationalization_ is how the application is made to support multiple languages and the _localization_ is how the application is adapted to the language required for the user.

## Programming languages supported
This tool is used to translate applications in different programming languages, for example:
* **PHP**
* Java
* PERL
* C
* Python
* C#
* Shell
* and more (you can find all programming languages [here](https://www.gnu.org/software/gettext/manual/gettext.html#Translators-for-other-Languages)).

## How it works?
We use the files **.po** which contains all strings to translate and the files **.mo**, these files are binaries which are used for the machine to translate the application, both files have all strings but in different languages, understandable for each user (human and machine).
You should use a file **.po** for each language and located in a special folder which has the name of the language.

### Structure of languages supported
**GNU gettext** use the local names of the system with the structure _"ll_CC"_ where _ll_ is the code **ISO 639** for the code of language and _CC_ is the code **ISO 3166** of the country, for example, if I live in Mexico the local name is "es_MX" where _es_ is the code for the Spanish language and _MX_ the code of Mexico.

Also, there are many local names which support different characters encodings today is used **UTF-8** in most cases but also exist **ISO-8859-1**. To add a character encoding in the locale name you use the next syntax: _"ll_CC.encoding"_ where _encoding_ is the name of the character encoding. For example, I would use UTF-8 with the French language, the local name for this example is: "fr_FR.UTF8".

You can find all codes **ISO 639** [here](https://www.gnu.org/software/gettext/manual/gettext.html#Language-Codes) and the codes **ISO 3166** [here](https://www.gnu.org/software/gettext/manual/gettext.html#Country-Codes).

You can see the complete documentation of **GNU gettext** [here](https://www.gnu.org/software/gettext/manual/gettext.html).

### Folder structure
We recommend use the next structure for all languages:

locale **/** ll_CC **/** LC_MESSAGES **/** file.po

* The folder **locale** is the main folder where all languages supported for the application stay.
* **ll_CC** is the local name of the translation, you must use this to difference between the other translations.
* **LC_MESSAGES** is the folder for the file **.po**, the name of this file is for your consideration.

Example: locale **/** fr_FR **/** LC_MESSAGES **/** messages.po

**Note:** This structure must be in the root folder of the application

### How to obtain the strings?

This is easy you must change the string with this structure, this exemple use PHP:

`<?php echo "This is a string"; ?>`
to
`<?php echo _("This is a string");?>`

The structure is not complicated only use `_("string")`.

## Implemented in CORAL
In the ERMS CORAL you can find a new dropdown to change the language, now is supported French and English, the language is automatically identified by CORAL but you can change the language if you prefer.

Some modules of CORAL have the dropdown in the top-right on the page because this is visible for the user to change the language without interfering with the content of each page, only the module "auth" and "reports" are the dropdown in the bottom side because in the right side interfering with the dynamic content of these modules.