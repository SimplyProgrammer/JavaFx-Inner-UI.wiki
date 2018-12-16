### How it works?
As we already know Manager do a lot of work and make whole thing easier to work with. But how it exctly works? Well we can say: "In simplicity is beauty!", Manager itself is something like Utility class, it means everything inside is static. Manager works on principle of one List and one Thread called ManagementThread. Manager's ManagementThread is thread with foreach loop where is everything doing, updating all windows, removing closed windows. Simply this is place where Manager manage all windows what is on his List. In version 1.0.0 and 1.0.5 this ManagementThread starts right after your Javafx application starts, and stop when your Javafx application stops (`System.exit(0)`). But since 1.1.0, it run only when some window exists. Always when you create a new instance of any type of window it automaticaly add itself to Manager's List. Thats why, all what you need to do is<br> write somewhere `new EmptyWindow(100, 100, 300, 200, root);`.
#
### Methods
<h4>static void Add(WindowBase window)</h4>
Gole: Add any type of window in to manager. <br>
Since: 1.0.0 - 1.0.5 <br>
In 1.0.0 and 1.0.5 Manager has only this method which is practicaly useless because as we already know window add itself to Manager's list automaticaly use this method and we don't want to add one window twice! That's why you don't find this method since 1.1.0 it still exists but is not public any more.
<br>
<h4>static WindowBase Get(int index)</h4>
Gole: Returns window from Manager's List by index. <br>
Since: 1.1.0
<br>
<h4>static int IndexOf(WindowBase window)</h4>
Gole: Returns index of window on Manager's List. <br>
Since: 1.1.0
<br>
<h4>static WindowBase GetRand()</h4>
Gole: Returns random window from Manager's List. <br>
Since: 1.1.0
<br>
<h4>static int ActiveCount()</h4>
Gole: Returns how many windows are updating right now. In other words size of Manager's List. <br>
Since: 1.1.0
<br>
<h4>static boolean containsWindowType(Class<? extends WindowBase> type)</h4>
Gole: Returns true if Manager's List contains any window of type... <br>
Since: 1.1.0
<br>
<h4>public static void CloseAll()</h4>
Gole: Close all windows. <br>
Since: 1.1.0
<br>
<h4>static boolean isSleeping()</h4>
Gole: Returns true if ManagementThread is stopped. In other words return true if Manager's List is empty. <br>
Since: 1.1.0
<br>
<h4>static void setNeverSleep(boolean neverSleep)</h4>
Gole: Set neverSleep varible on... <br>
Since: 1.1.0 <br>
As we already know since 1.1.0 Manager's ManagementThread run only when some window exists. But if you set this on true ManagementThread will never going to sleep/stop like in older versions.
<br>

<h4>static boolean canSleep()</h4>
Gole: Returns true if Manager's ManagementThread can go to sleep. In other words return true if ManagementThread can stop when Manager's List don't contains any window. <br>
Since: 1.1.0

#