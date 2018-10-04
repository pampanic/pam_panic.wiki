This article will show you how you can help to translate this project.

# General preparation
1. Install git, gettext and po4a.
2. Fork this project.
3. Clone your fork on your computer.
4. (Optional:) Get an editor for po files or use an online service for it.

Are you new to .po files? You might want to read about [The .po structure](https://github.com/pampanic/pam_panic/wiki/The-.po-structure).


# Translating the program

## Steps to do
1. Change into the `po` directory.
2. Run `msginit --locale=<your locale here>` (for example `msginit --locale=de_DE.UTF-8`). This will ask for your mail adress. It will generate a file ending with `.po` which you want to translate.
3. Change the header from `"Last-Translator: <your.mail@address.tld>\n"` to `"Last-Translator: Your Name <your.mail@address.tld>\n"`
4. Do your translation. (You can use some .po translation programs or use online services for it)
5. Add your language to the `LINGUAS` file.


## Translation notes: pam_panic program 
- Please fill out translations even if they're the same, like digits.
- Please keep the formatting of the words like in the original; e.g. `ERROR` should be kept uppercase.
- Please don't translate words in surrounding of `\"`, for example `\"allow\"`.
- Please include all spaces and special characters like in `msgid`.


# Translating the man pages

## Steps to do
1. Change into the `po4a` directory.
2. Run `msginit --locale=<your locale here>` (for example `msginit --locale=de_DE.UTF-8`). This will ask for your mail adress. It will generate a file ending with `.po` which you want to translate.
3. Change the header from "Last-Translator: <your.mail@address.tld>" to "Last-Translator: Your Name <your.mail@address.tld>"

## Translating notes: man pages
- Please fill out translations even if they're the same, like digits or other things.
- Translate `__PAMPANICSO__`, `__PAMPANICPW__`, `__PPASSFILE__` and other weird looking stuff exactly like they're looking.
- Please don't translate the words "reboot", "poweroff", "serious", "allow" and "reject", but include them in your text. Those are surrounded by escape sequences like "B<reboot>" (which means "make the word "reboot" big).
- Please include all spaces and special characters like in `msgid`, like `\"`, B<allow>, `E<lt>yourmailadress@foo.comE<gt>`.
- Seeing
  ```
  msgid ""
  "This man page has been revised by Jordy Dickinson E<lt>jordy."
  "dickinson@icloud.comE<gt>."
  ```
  Put your own name and mail address into the msgstr, with a sentence like `This man page has been translated by Name E<lt>mail@address.tldE<gt>` (translated of course).


## Integration of the man pages

- Open `src/pam_panic/man/Makefile.am` and put your new language in the `nobase_dist_cant_believe_its_not_man_DATA` list. Note that you have to add a `\` at the end of the last entry. It will look like "<yourISOlanghere>/man8/pam_panic.8.gz \".
- Same thing for `src/pam_panic_pw/man/Makefile.am`.


# Send a pull request

After you're satisfied with your work, make a pull request.

