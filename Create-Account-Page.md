# CreateAccountPage

Page allows logged in users to create new accounts using a form.

## Design

### LoadPage

This method sets all the base data, such as the dropdown lists for choosing account type and currency. It then renders a form where the user can choose: "_account type, account currency, deposit amount and a custom account label_". A button with the text "Create New Account" is created, that when pressed calls the `CreateAccountHandler` method. 

### CreateAccountHandler

Creates a new account for the user that's currently viewing the page using the `CreateAccount` method in `AccountManager`. Switches to a confirm page to show the user what they have created. 

<img width="1073" height="548" alt="image" src="https://github.com/user-attachments/assets/59cbbc83-30bd-49d0-9f1a-d80e0ec3d7ee" />
