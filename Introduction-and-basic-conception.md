### Introduction 
This library alows you to add custom inner window in to your javafx application, theese windows are looking very similar to windows in real windows system (see on image). You can easily add elements (Nodes) like buttons, labels and stuff like that. You can also customize window by your self by changing colors, sizes and others.
![image](https://user-images.githubusercontent.com/39063786/47602280-0f26c900-d9dd-11e8-90aa-fdca8bd1b3ea.png)

##

### Basic conception 
In current version of product we have 7 types of windows: Empty, Moveable, Closeable, Resizable and Alert, Confirm, Prompt. Theese windows extends window base what is abstract class. This class contains basics what every window should have. There is class manager what is probbably most important class in this library. These class do alot of stuff easyer for you! For example you dont have to create any animation timer or thread where you update windows positions and other varibles or you dont have to do alot of work with closed windows. Manager will do alotof work for you. Basicly all what you need to do is write somewhere in your javafx application code `new EmptyWindow(100, 100, 300, 200, root);` and enjoy the results of your work. Everything what you need is root (Group).

##

# Inheritance sequence
![innerui graph v2](https://user-images.githubusercontent.com/39063786/47602284-206fd580-d9dd-11e8-88f0-9d410bd2e761.png)