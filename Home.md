code_lines_counter()   
                                                                                                                               
NAME
       code_lines_counter - generate summary of written lines of code (and not only)

SYNOPSIS
       code_lines_counter [OPTIONS]

DESCRIPTION
       code_lines_counter  is  a  simple  tool used to generate report about written lines of code, in every language (from config file), found in given directory with all
       sub-directories

REMARKS
       Line counter exclude all stuff described in .gitignore files inside searched directory. By adding this file to viewed directory you can easly exclude files that you
       don't want to take into account during the counting If you want to exclude extra files without changing .gitignore files inside searched directories, you can easily
       to this by OPTION --add-ignored

OPTIONS
       -a, --add-lang [language_name][extension1]<extension2>...
              Add new extension/extensions with corresponding language_name to config file.

       -r, --remove-lang [language_name][extension1]<extension2>...
              Remove extension/extensions with assigned language_name from config file.

       -l, --list
              Print all saved languages with assigned extensions, from config file

       -d, --dir [directory_path]
              Print report with lines of code for given directory with all sub-directories

       -h, --help
              Display this man page

       --add-ignored [localization/file]<localization/file>...
              Add extra ignored files / directories to code_lines_counter

              (Take into consideration that code_lines_counter automatically exclude all files / localizations from .gitignore files inside searched directory !)

       --remove-ignored [localization/file]<localization/file>...
              Remove extra ignored files / directories code_lines_counter

              (Take into consideration that code_lines_counter automatically exclude all files / localizations from .gitignore files inside searched directory !)

--show-ignored
              Show all extra ignored files / directories

              (Take into consideration that code_lines_counter automatically exclude all files / localizations from .gitignore files inside searched directory !)

COPYRIGHT
       MIT LICENCE, Łukasz Gajerski (https://github.com/Ukasz09)
