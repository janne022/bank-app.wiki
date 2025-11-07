# LoanPage.cs

Page to let the user take out new loans with their loan accounts. 

## Design

### LoadPage

Sets the main navigation bar for the page, and adds design and a form where the user can input the loan amount they want to loan. Below form a button is created that the user can press to call the `CreateLoanHandler` method. 

### CreateLoanHandler

Converts the input string value from the input form into a `decimal`, and passes all data into `DisburseLoan` method from `LoanManager`, to automatically create a new loan for the users loan account. 

<img width="1080" height="553" alt="image" src="https://github.com/user-attachments/assets/edfba9de-b784-46ab-9171-093dd4b3ba31" />
