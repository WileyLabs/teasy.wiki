Page concept description is in progress...

Page basically represents the entire browser window with all content. Therefore it should contain all possible actions that a user can do on a page.

# Naming conventions
### Class

Page class name should end with '**Page**' word e.g. _HomePage_, _LoginPage_, _SettingsPage_.

### Methods

For better reusability and understandability of a code, it is recommended to stick to a limited number of keywords to start method names with. 

* All **click methods** should start with a word '**click**' and clearly define an object being clicked e.g. _clickLoginButton_, _clickUserLink_, _clickHeader_.

* All **input text methods** should start with a word '**input**' and clearly define an object being input e.g. _inputFirstName_, _inputPassword_, _inputAnyNumber_.

* All **select methods** should start with a word '**select**' and clearly define an object being selected e.g. _selectFirstOption_, _selectCountry_, _selectRandomYear_.