We tested ThriftEZ using lint, basic instrumentation tests on our Budget, BudgetCategory, and Expenditure objects, as well as through usability testing with a group of 5 users. 

Lint proved very useful for finding small, but not necessarily insubstantial errors in our code. The only true "error" we had has marked by Lint were around 14 cases of reused ids on some of our views. While normal use of our app was not halted or even hindered in anyway by these reuses (as the specific views were just spaces used for formatting and not ever manipulated by the program) it is still good to give them unique names in order to avoid confusion when formatting in the future. 

We used instrumentation tests to tests the functionality of our three main objects: Budget, BudgetCategory, and Expenditure. Through these tests we discovered that a few small changes needed to be made in our code. For example: we decided to add expenditure constructors instead of totally relying on getters and setters for data creation, and we also modified the BudgetCategory constructor to avoid passing data to null pointers. We also noticed a small bit of extraneous data modification in some parts of the Budget code, specifically during our addCategory and removeCategory functions.

Overall, neither Lint nor instrumentation testing found many heinous problems, though that may be due to the simplicity of our app. We currently do not have many dependencies (only Realm for data management and Fabric for Crash reports), and most of ThriftEZ' functionality is simply data storage and reading. When we add the calendar functionality in the near future, however, we will probably have more dependencies to worry about. We had also tried UI testing with Espresso, but decided that our UI was a little too simple to need extensive testing through an outside program. 
 
The small user base that we tested on gave us a few ideas, some of which we changed immediately, and some of which we have plans to change or implement in the near future. For instance, we made a couple of minor UI changes that the majority of the users suggested which we believe make the user experience easier and the app more clear to interact with. The users also suggested a calendar function, which we already planned on implementing next. 

TALK ABOUT PLAYING AROUND WITH CALENDAR FUNCTIONALITY, AND WHAT WE PLAN TO DO WITH IT

