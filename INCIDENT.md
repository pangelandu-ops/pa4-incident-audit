## Fault 1: down device were unsorted

Symptom: down devices were returned in the wrong order
Cause:   The lsit of down devices were not sorted
Fix:  added (sorted()) to the down list in linkwatch.py
Prevent: Run automated tests to verifiy defvice order


## Fault 2: Reveresed uptime arguments
Symptom: Uptime returned 200% insted of 50%
Cause : the function arguments were reversed
Fix: Swapped the arguments in uptime function call
prevent: use named arguments to avoind incorent argument order


## Fault 3: Missing repo checkout 

Symptom: The test hob couldnt access the project files
Cause : the checkout step was missing from the test job
Fix : added action/checkout@v5 to ci.yml
prevent: ensure the repo is checked out before running tests

## Fault 4 : jenkins ignores failed tests 

symptom: the pipeline could succeed even if tests failed
cause:  the || true cmd ignored failed exit codes
Fix: removed || true from the test stage in jenkins file
Prevent: verify that failed tests cause the pipeline to fail

## Fault 5: build arguments declared too late

Symptom: the seed label does not receive the correct value
cause : SEED was used before beeing declared
Fix : Moved ARG SEED above the LABEL instruction in Dockerfile
Prevent : Declare build arguments before referancing them


## Fault 6: Incorrect port mapping format

Symptom: Docker Compose cannot validate the port configuration
Cause: Ports was defined as a string instead of a list
Fix: Changed the ports configuration to a list in compose.yaml
Prevent: Validate Compose files using docker compose config


## Fault 7: Incorrect creates path

Symptom: ansible may repeatedly attempt to start the server
Cause: the creates parameter checks the wrong directory
Fix: Changed the creates path to the application directory
Prevent: Ensure file paths match the working directory


## Fault 8: Incorrect health check validation

Symptom: The health check may accept an incorrect seed
Cause:   The condition searches for a substring instead of comparing exact values
Fix:     Changed the condition to compare the JSON seed with the expected seed
Prevent: Validate individual JSON fields using exact comparisons
