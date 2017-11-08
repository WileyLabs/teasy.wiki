# Page concept
Page basically represents the entire browser window with all content. Therefore it should contain all possible actions that a user can do on a page.

It is highly recommended to follow [single responsibility principle](https://en.wikipedia.org/wiki/Single_responsibility_principle) while developing page methods. Each method should represent one action that user can do on a page.

# Naming conventions
### Class

Page class name should end with '**Page**' word e.g. _HomePage_, _LoginPage_, _SettingsPage_.

### Action methods

For better reusability and understandability of a code, it is recommended to stick to a limited number of keywords to start method names with. 

* All **click methods** should start with a word '**click**' and clearly define an object being clicked e.g. _clickLoginButton_, _clickUserLink_, _clickHeader_.

* All **input text methods** should start with a word '**input**' and clearly define an object being input e.g. _inputFirstName_, _inputPassword_, _inputAnyNumber_.

* All **select methods** should start with a word '**select**' and clearly define an object being selected e.g. _selectFirstOption_, _selectCountry_, _selectRandomYear_.

### Check methods
* All **check methods** should start with a word '**check**' and clearly define what is being checked e.g. _checkFirstName_, _checkImageIsLoaded_, _checkHeaderText_.

All checks that verify that some element is visible on the screen should be named using the following pattern:
**check{specify_element}IsDisplayed** e.g. _checkLoginButtonIsDisplayed_, _checkUserLinkIsDisplayed_. 

### Block methods

* All **block methods** should start with a word '**get**' and end with a word '**Block**' and clearly define what block is being returned e.g.
_getLoginBlock_, _getHeaderBlock_.
