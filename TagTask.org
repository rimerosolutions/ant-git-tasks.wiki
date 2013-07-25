** Description

Create a git tag.

** Attributes

| Name        | Description                                                     | Required |
|-------------+-----------------------------------------------------------------+----------|
| message     | Sets the commit message                                         | false    |
| name        | Sets the Git Tag name                                           | true     |
| failonerror | Whether or not an exception should be thrown if the task fails. | false    |
| settingsref | Sets a git settings reference                                   | false    |
| unless      | Do not execute unless a given condition is met                  | false    |
| if          | Continue execution only if a condition is met                   | false    |
| uri         | Sets the git repository uri                                     | false    |
| directory   | Sets the Git repository directory                               | true     |
