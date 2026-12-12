## Fault 1: down device were unsorted

Symptom: down devices were returned in the wrong order
Cause:   The lsit of down devices were not sorted
Fix:  added (sorted()) to the down list in linkwatch.py
Prevent: Run automated tests to verifiy defvice order

