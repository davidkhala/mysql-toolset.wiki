## No Multiplexing
- MySQL sessions are not multiplexing - they cannot execute multiple commands at the same time. If you need to execute multiple commands with MySQL at the same time, you need multiple sessions
- So, any execution scheduling system must strictly serialize its own access to that session, if it stick to reuse same session.

## No Row based security
- You need to create another view to simulate it insecurely. 

## schema change
When `ALTER TABLE` upon big table, it will introduce lock on table or performance degration
- Solution to make online schema change, in general is 
  - create the *ghost* table (with targeted schema)
  - streaming load data to ghost table
  - CDC upcoming change
  - redirect to ghost table (traffic steering of table renaming)
- Solution boxes
  - https://github.com/github/gh-ost