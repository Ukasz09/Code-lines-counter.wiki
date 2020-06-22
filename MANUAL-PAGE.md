**NAME** 
- `code_lines_counter` - Generate a summary report of written lines of code (and not only)

**SYNOPSIS**
- `code_lines_counter [OPTIONS]`

**DESCRIPTION**
- `code_lines_counter`  is a simple tool used to generate report about written lines of code for given directory, with all sub-directories

**REMARKS**
- Line counter exclude all stuff described in _.gitignore_ files inside processed directory. In case of excluding files that you don't want to take into account during the counting, you need to add it to this _.gitignore_ files or you can just add excludeed localizations by using _OPTION_ `--add-ignored`

**OPTIONS**
- `-a, --add-lang [language_name][extension1]<extension2>...`
  - Add new _extension / extensions_ with corresponding _language_name_ to config file.

- `-r, --remove-lang [language_name][extension1]<extension2>...` <br/>
  - Remove _extension / extensions_ with assigned _language_name_ from config file.

- `-l, --list`
  - Print all saved languages with assigned extensions, from config file

- `-d, --dir [directory_path]`
  - Print report with lines of code for given directory with all sub-directories

- `-h, --help`
  - Display this man page

- `--add-ignored [localization/file]<localization/file>...`
  - Add excludeed files / directories from counting process <br/>

_(Take into consideration that code_lines_counter automatically exclude all files / localizations from _.gitignore_ files inside searched directory !)_

- `--remove-ignored [localization/file]<localization/file>...`
  - Readd excludeed files / directories from counting process  <br/>

_(Take into consideration that code_lines_counter automatically exclude all files / localizations from _.gitignore_ files inside searched directory !)_

- `--show-ignored`
  - Show all extra ignored files / directories <br/>

_(Take into consideration that code_lines_counter automatically exclude all files / localizations from _.gitignore_ files inside searched directory !)_

**COPYRIGHT**
- [MIT LICENCE](https://en.wikipedia.org/wiki/MIT_License), **Łukasz Gajerski** (https://github.com/Ukasz09)