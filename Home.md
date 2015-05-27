# Intellij Perl Plugin
## Legend
1. [Features](#features)
2. [Project Structure](#project-structure)
3. [Usage](#usage)
4. [What's on the agenda](#whats-on-the-agenda)

## Features
* perl project/module creation
* perl sdk selection support
* support for .pm and .pl files (with the famous camel icon)
* syntax highlighting
* OO autocompletion for packages, with the `->` symbol you access all the subroutines (including inherited subroutines from parent packages)
* subroutines autocompletion with arguments (for subs with the `my ($arg1,$arg2,$arg3) = @_;` pattern )
* if a subroutine has the argument $self or $class or $proto it will be hidden under the assumption that this sub is meant for an instance call
* autocompletion of packages names
* autocompletion of attributes like: scalars,arrays and hashes.(scoping isn't supported yet)
* row icons (gutter/annotation icon) like packages that allows you to access to the package's file in a single click.
* search by package name with CTRL+N
* search by perl relevant files with CTRL+SHIFT+N
* ability to run perl scripts (.pl files) from context menu and run configuration menus

## Project Structure
* actions - contains Intellij's actions
* bo - contains the base elements that we detect and interact like packages,subs,imports,arguments,etc...
* components - basic components that are defined in the plugin.xml
* extensions - all the extensions (language features) that are defined in the plugin.xml
* filters - for now just the file filter
* language - File related to the language like parser,lexer,etc...
* psi - all the basic psi interfaces and implementations
* resources.icons - all the icons

## Usage
1. compile and install the plugin's jar / run the project as sdk version
2. create a new perl project (optional)
3. select the sources folder (make sure to set it in project structure - so the folder will become blue)
4. press CTRL+SHIFT+G after the indexing has finished (if your source folder was already selected on startup you can skip this step)
5. if you can create a perl project don't see perl icon next to .pl and .pm files: you need to configure the perl file types in  Settings | File Types.

## What's on the agenda
* performance improvements
* add support for webstorm
* create BNF for perl
* better handling of updating cache while editing files
* support references which will allow:
    * ctrl click imports
    * add formatting support
    * add scoping blocks (for subs,variables etc...)
    * support refactoring
    * support go to definition
* allow to debug perl scripts
