### Simple Factory Idiom 
This is just a method in a separate class. This method is responsible for constructing different type of objects so that the client does not have to do a 'new'.

### Factory Method Pattern
In this pattern the onus of object creation is delegated to subclasses. The superclass factory declares an abstract createObject method. The subclasses have the responsibility of constructing the right object. For example, if you are a bank who operates in US and Canada and you need to provide openAccount functionality based on location. You can do so using Factory Method pattern.<br/>

1. Create an abstract class **NewAccountHandler** and declare an abstact method **openAccount()**<br/>

2. Create two concrete sub classes **USNewAccountHandler** and **CanadianNewAccountHandler** and let them extend **NewAccountHandler**.<br/>

3. Now when the client needs to open a new account it would know before hand for which location it want to open an account. It will instantiate that factory and call openAccount method on it. The factory knows to which region it belongs and will instantiate the correct concrete implementation **USAccount** or **CanadaAccount**.
