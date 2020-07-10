## Swift Best Practices
Swift best practices are a budding subject. There are plenty of tips here and there but not many collections of all of them in one place. The purpose of this article is to try and collect as much Swift wisdom as possible and put it in one place. 

### Minimum Requirements
Before touching any code, it is a good idea to find out what the minimum version of iOS you will support and also which platforms you are going to be coding for. For example: If you are coding for both iPhone and iPad, your approach will be dramatically different. You should also know which iPhone models you are coding for so you can test accordingly. https://developer.apple.com/support/app-store/
https://david-smith.org/iosversionstats/

### IDE-Use Xcode
Xcode is arguably the best and only tool for making iOS/iPad/Mac/TvOS apps. It has the most sophisticated and useful set of tools.
https://apps.apple.com/us/app/xcode/id497799835?mt=12

### Repository Management - Use Git
Git is the standard VCS in use in virtually every software development field. It provides superior tools and experience.
https://git-scm.com/

### Dependency Manager - Use SPM
Swift package manager has recently been released for iOS
it should be used, or if it is not sufficient, CocoaPods is recommended for it's ease of use and wide-scale support.
https://swift.org/package-manager/
https://cocoapods.org/

### Architecture
Use a predefined architecture like: MVC, MVP, MVVM, VIPER. 
It might be better to stay away from obscure patterns unless there is a compelling reason ot use them. This will make your code more readable and accessible. New devs will be able to easily navigate the code as well as learn any gaps independently. It might be worth noting that Apple defaults to MVC for UIKit projects and MVVM for SwiftUI.

### Modularize your code
This helps with readability and also packages your code nicely by section. It makes things much more intuitive in general.

### Singletons
Don't overuse singletons. Singletons are global state. Generally should be avoided or if used, should be used judiciously.

### Do not force unwrap optionals
This will eventually lead to a crash. Use guard or if let statements to resolve these, but do not leave force unwrapped optionals as will will inevitably lead to a crash.

### SOLID principles 
Even though some of these might be a bit dated. They might be good to keep in mind since many of the ideas are still valid today.

_S-Single Responsibility Principle (known as SRP)_

_O-Open/Closed Principle_

_L-Liskov's Substitution Principle_

_I-Interface Segregation Principle_

_D-Dependency Inversion Principle_

***


S-A class should have one and only one responsibility

O-A classes should be open for extension but closed for modification. This is already part of OOP, and implies inheritence. Composition is a better pattern through which this should be applied.

L-A parent classes should be easily substituted with their child classes without blowing up the application. Again, this has to do with inheritence as well as protocol oriented programming.

I-Many client specific interfaces are better than one general interface. Break down functionality for better implementation.

D-Classes should depend on abstraction but not on concretion. This is another way to say loose coupling and use of interfaces. It's better to bind to an interface than a concrete type. This gives you the ability to test better as well as swap out functionality without changing your program at large.

### Converting JSON to Types
Use Codable to convert JSON data to internal types. This has become the standard and easiest way to accomplish this. You can use something like Quicktype to make it even easier.
https://app.quicktype.io/

### Use Rswift
This should really be built directly into Swift, but unfortunately it is not. Rswift can save you a lot of time and headaches in terms of managing strings, assets, colors, reuse identifier names and more. 
https://github.com/mac-cain13/R.swift

### Remove constants from your code where possible
These should be managed and stored in files external to the program for easy configuration and changes.

### Avoid custom things if possible
Custom is hard. Stock is easy. If possible try and resolve problems with stock solutions. It's much easier and more efficient to plug in something that exists than spend days or maybe even weeks building something custom.

### Add unit tests to every PR
Of course there are always exceptions, but in general this is great to have.
Do not store delegation or data source methods in the view controller
Store these methods in a delegate class for cleaner organization.

### Use PDF SVG Images
These are the easiest images to manage and generally you only need one.

### Avoid deep nesting of code
One example of this is the http://www.thomashanning.com/the-pyramid-of-doom/ flat code is generally more readable and easier to understand.

### Use Accessibility Identifiers in UI Testing
Use Accessibility Identifiers for more stable tests. You can assign an Accessibility Identifier to each stage element and avoid relying on the actual content to test not just your UI but the general screen structure,
using this approach.

### Disable animations during UI testing
This will help speed up your tests. All you have to do is detect your UI test 
UIView.setAnimationsEnabled(false)

### UI updates should happen on the main thread
Updating the UI on another thread can impact performance negatively and make the app appear to be slow.  

