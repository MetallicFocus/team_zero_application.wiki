# Input Validations
###  The following list is composed of elements that serve as input for the registration of a new user or login of an existing user. Each element has a specific set of validation rules, as found below:

1) **Username/Name**:
    * It does not contain illegal characters (anything except '-', '.' and '_')
    * It does not start with numbers
    * It is between 3 and 30 characters
2) **Password**:
    * Password contains at least 1 uppercase character
    * Password contains at least 1 lowercase character
    * Password contains at least 1 digit
    * Password contains at least 1 special character (from the list '@#!?$%^&+')
    * Password must not contain white spaces
    * Password is between 6 and 30 characters
3) **E-Mail**:
    * E-mail contains only one '@' character
    * E-mail contains at least a dot ('.')
    * E-mail contains between 2 and 6 characters after a dot ('.')