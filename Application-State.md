**First principal** of Redux is that everything that changes in the app, including the data and UI state, is contained in a single object State Tree.

**Second principal** of Redux is that the State Tree is redundent: you may not modify or write through it.  Instead, an Action is needed to be disbatched. An Action is a plain Javascript object that explains minimally what has changed in the application.

_Pure functions_- te return values depend soley on the values of their arguments. Do not have any observable side-effects. They are predictable. They do not modify the values passed to them.

_Impure functions_- do everything the opposite of the pure functions: they may have side-effects, may opperate on the DOM and they may modify values passed to them.  

**Third principal** of Redux is taht to describe State mutations, you must write a function that takes the previous state of the app, the action being disbatched and returns the next state of the app.  te function is called the Reducer.
