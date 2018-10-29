### How it works?
As we already know Manager do a lot of work and make whole thing easier to work with. But how it exctly works? Well we can say: "In simplicity is beauty!", Manager itself is something like Utility class, it means everything inside is static. Manager works on principle of one List and one Iterator. In version 1.0.0 and 1.0.5 this Iterator starts right after your Javafx application starts, and stop when your Javafx application (`System.exit(0)`). But since 1.1.0, it runs only when some window exists. Manager manage all windows what is in the List. Always when you create a new instance ow any type of window it automaticaly add itself to Manager's List. Thats why, all what you need to do is<br> write somewhere `new EmptyWindow(100, 100, 300, 200, root);`.
#
### Methods
Gole: Add any type of window in to manager.
In 1.0.0 and 1.0.5 Manager has only this method which is practicaly useless because as we already know window add itself in to Manager's list automaticaly use this method.
`void Add(WindowBase window)`
#