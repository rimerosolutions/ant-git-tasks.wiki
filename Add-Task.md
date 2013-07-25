** Description

Add files

** Attributes

| Name        | Description                                                                                                                   | Required |
|-------------+-------------------------------------------------------------------------------------------------------------------------------+----------|
| update      | If set to true, the command only matches filepattern against already tracked files in the index rather than the working tree. | false    |
| failonerror | Whether or not an exception should be thrown if the task fails.                                                               | false    |
| settingsref | Sets a git settings reference                                                                                                 | false    |
| unless      | Do not execute unless a given condition is met                                                                                | false    |
| if          | Continue execution only if a condition is met                                                                                 | false    |
| uri         | Sets the git repository uri                                                                                                   | false    |
| directory   | Sets the Git repository directory                                                                                             | true     |

** Nested elements

| Name    | Description                                                  |
|---------+--------------------------------------------------------------|
| fileset | Configure the fileset(s) of files to add to revision control |
