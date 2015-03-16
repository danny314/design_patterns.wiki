### Simple Factory Idiom 
This is not really a pattern but an idiom. Create a method in a separate class. This method is responsible for constructing different type of objects so that the client does not have to do a 'new'. This makes sure that object construction logic exists only in the factory and is not spread throughout the client code.

### Factory Method Pattern
In this pattern the onus of object creation is delegated to subclasses. The superclass factory declares an abstract createObject method. The subclasses have the responsibility of constructing the right object. For example, if you are a bank who operates in US and Canada and you need to provide openAccount functionality based on location. You can do so using Factory Method pattern.<br/>

1. Create an abstract class **NewAccountHandler** and declare an abstact method **openAccount()**<br/>

2. Create two concrete sub classes **USNewAccountHandler** and **CanadianNewAccountHandler** and let them extend **NewAccountHandler**.<br/>

3. Now when the client needs to open a new account it would know before hand for which location it want to open an account. It will instantiate that factory and call openAccount method on it. The factory knows to which region it belongs and will instantiate the correct concrete implementation **USAccount** or **CanadaAccount**.

This is very useful when the client is working solely with the superclass abstraction. This way the client does not have to worry about concrete implementations.

### Abstract Factory Pattern
This pattern is used to construct a family of related objects. This pattern ensures that wrong combination of objects is not used. For example, taking the above bank example, let's say opening the account requires **Address** and **SSN** objects. However Canadian and US accounts have different implementations of these two objects and for Canadian account a Canadian address and a Canadian SIN must be used whereas for a US account a US address and US SSN must be used. An account that has a US address but a Canadian SIN is an invalid combination and should not be allowed. This can be enforced by using abstract factory pattern. Do the following -

1. Create an interface **AccountDetailsFactory**. This is our abstract factory. It has two methods **createAddress()** and **createSSN**.

2. Now create two classes that implement this interface **USAccountDetailsFactory** and **CanadianAccountDetailsFactory**. These concrete factories will instantiate the correct class for address and SSN based on whether it is a US or Canadian account.

3. While constructing a new account in **CanadianNewAccountHandler** and **USNewAccountHandler** pass in the factories constructed in step 2. When the accounts are being constructed the handler will use the details factory to instantiate the right type of address and SSN.

###Differences between Factory method and Abstract Factory
Abstract factory is used to construct a family of related objects to disallow wrong combination being constructed. Factory method uses inheritance while abstract factory uses composition to achieve its goals.