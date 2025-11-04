# Invokables include the following classes:

* IInvokable (Interface)
* InvokableOne
* InvokableTwo
* InvokableThree
* InvokableFour
* InvokableFive
* InvokableSix
* InvokableSeven

Invokable class is a wrapper that allows methods with 1-7 parameters to be passed and executed dynamically. This is used for the UI buttons in forms. 

## Design

### Constructor

Accepts an Action <T1 - T7> delegate and stores it as _action. It is a reference to a method that takes (1 to 7) parameters and returns nothing. How many parameters depends on which class is used in the range (InvokableOne => InvokableSeven).

### Invoke

Implements the IInvokable interface, and accepts an array of objects as parameters. Extracts the number of elements depending on how many there are (1 - 7), and casts them to types (T1, T2, T3...... etc respectively) and then executes the stored _action method with those parameters. 