**NAME** 
- `code_lines_counter` - Generate a summary report of written lines of code (and not only)

**SYNOPSIS**
- `code_lines_counter [OPTIONS]`

**DESCRIPTION**
- `code_lines_counter` - generate report about written lines of code and comments, with ommiting empty lines, for given directory and all sub-directories

**REMARKS**
- Line counter exclude all stuff described in _.gitignore_ files inside processed directory. In case of excluding files that you don't want to take into account during the counting, you need to add it to this _.gitignore_ files or you can just add excludeed localizations by using _OPTION_ `--add-ignored`

**OPTIONS**
- `-a, --add-lang [LANG_NAME] [EXTENSION_1] <EXTENSION_2> ...`
  - Add new _extension / extensions_ with corresponding _language_name_ to config file.

- `-r, --remove-lang [LANG_NAME] [EXTENSION_1] <EXTENSION_2> ...` <br/>
  - Remove _extension / extensions_ with assigned _language_name_ from config file.

- `-l, --list`
  - Print all saved languages with assigned extensions, from config file

- `-d, --dir [DIR_PATH]`
  - Print report with lines of code for given directory with all sub-directories

- `-h, --help`
  - Display this man page

- `--add-ignored [LOCALIZATION / FILE] <LOCALIZATION / FILE> ...`
  - Add excludeed files / directories from counting process <br/>

_(Take into consideration that code_lines_counter automatically exclude all files / localizations from _.gitignore_ files inside searched directory !)_

- `--remove-ignored [LOCALIZATION / FILE] <LOCALIZATION / FILE> ...`
  - Readd excludeed files / directories from counting process  <br/>

_(Take into consideration that code_lines_counter automatically exclude all files / localizations from _.gitignore_ files inside searched directory !)_

- `--show-ignored`
  - Show all extra ignored files / directories <br/>

_(Take into consideration that code_lines_counter automatically exclude all files / localizations from _.gitignore_ files inside searched directory !)_

- `--add-single-comment [LANG_NAME] [COMMENT_SIGN]`
  - Add change existed single comment sign for given language

- `--remove-single-comment [LANG_NAME]`
  - Remove existed single comment sign for given language

- `--add-multiple-comment [LANG_NAME] [COMMENT_START_SIGN] [COMMENT_END_SIGN]`
   - Add  change existed multiple (block) comment signs for given language

- `--remove-multiple-comment [LANG_NAME]`
  - Remove existed multiple (block) comment sign for given language

- `--show-comments-list`
  - Show all saved comments signs (single and multiple)

**COPYRIGHT**
- [MIT LICENCE](https://en.wikipedia.org/wiki/MIT_License), **Łukasz Gajerski** (https://github.com/Ukasz09)