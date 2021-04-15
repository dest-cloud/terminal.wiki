# Concept
A workspace should contain a set of variables and commands for a common goald.

## Commands in tree
The commands should be ordered in trees. Each branch contains either a list of commands or other branches.
A branch containing a list of command can define a namespace in case the same list of commands is opened multiple times in the same workspace.
For instance, if a project contains more than one git porject, a list of git command could be opend for each git project. With the name space the variables could be set for each git projects.

## List of variables
A workspace can contain multiple lists of variables with priority indexes as a way to set the order to override the variables.
In a dedicated folder outside the workspace with the same name as the workspace, the variables can be overriden. 