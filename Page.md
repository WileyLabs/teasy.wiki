Page basically represents the entire browser window with all content. Therefore it should contain all possible actions that a user can do on a page.

It is highly recommended to follow [single responsibility principle](https://en.wikipedia.org/wiki/Single_responsibility_principle) while developing page methods. Each method should represent one action that user can do on a page.

Сonsider

    inputLogin() {
        element(By.id("inputLogin").sendKeys("login");
    }

    inputPassword() {
        element(By.id("inputPassword").sendKeys("password");
    }

    clickLoginButton() {
        element(By.id("loginButton").click();
    }

Instead of
    
    login() {
        element(By.id("inputLogin").sendKeys("login");
        element(By.id("inputPassword").sendKeys("password");
        element(By.id("loginButton").click();
    }
