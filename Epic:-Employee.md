In this app everybody who has access to the program is considered a user. They might have different responsibilities though for instance nurse, head nurse, accountant, etc.

## Databases

### Employee Table:

* employee id
* first name
* last name
* date of birth
* preferred shift -> list
* weekly working days
* vacation days
* employee type -> head nurse, head of shift, nurse, accountant
* access right -> TODO: authentication
* employment status
* salary (monthly gross)

### EmployeeType Table:
* employee type id
* employee type

### VacationRequest Table:
* request id
* employee id
* start date
* end date
* request status


## User stories

### Employee data management

OK - As a HEAD NURSE by pressing a button I create a new employee

OK - As a HEAD NURSE by pressing a button I get the list of employees (+ remaining vacation days)

OK - As a HEAD NURSE by pressing a button I amend the details of an employee 

OK - As a HEAD NURSE by pressing a button I delete an employee (set status to inactive)

### Vacation requests

As a NURSE by selecting specific dates I send vacation request to HEAD NURSE

As a HEAD NURSE by listing vacations requests I can approve or decline requests

As a NURSE by pressing a button I can check my own working days

