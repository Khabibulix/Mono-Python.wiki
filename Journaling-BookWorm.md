## Step 1: Console application

### 31/05/2023:
That's how i see my project, please don't mind the austerity of the schema.

![Bookworm](https://github.com/Khabibulix/Mono-Python/assets/80721211/56f55f8c-27c2-4460-9110-51f7d163a0cb)

I want to store my books in a text file, i could have done it in an array, but i want my changes to be persistent. Moreover, an array is a nasty idea for this type of project. I'll need libraries to play with files for this project, i don't think i'll need more for the first step which is a console application.

### 01/06/2023:

Code is on its way. Today i made the implementation for consulting the list. The data structure for the list is now a dictionnary, to be ultra specific, it will be an OrderedDict because i'll need the index of each book later. I d'ont know yet that data structure but i'll make play with it tomorrow. I have another task to do: make a nicer print for all books, i don't like the style of the one i'm currently using.

![Sans titre](https://github.com/Khabibulix/Mono-Python/assets/80721211/42a7e1b2-0083-4dbe-8e1b-44bf78c8ab8a)

### 02/06/2023

I quitted the OrderedDict, a nested list is doing the job, I don't need to track the order of the books for now. I want it to be sorted by alphabetical order, i can practice my algo next, when the project will be more advanced.

The pretty print function is complete: <br>
![Sans titre](https://github.com/Khabibulix/Mono-Python/assets/80721211/45f2018b-ea32-4499-b378-0a919f61de90)

 I added structure to my code using functions to make it more readable, for me and for others. The next step will be to try/catch all inputs, because users are malicious. My code will be more more safe, maybe i'll need to explain how the console app works too. Because i'm the only user yet and i know how it works. Some documentation will be necessary, i'll add it to my todo. I don't think it will be too difficult.
 
 ### 03/06/2023
 
 A quick update about input validation, i think i'll be using Regex to assure my input are correct. I'll need a quick recap about try/except before.

### 04/06/2023

More config than code today. I wanted  to make TDD for this project, using pytest. But i forgot that i need to mock my inputs for that. I'm struggling with unittest.mock for now and my tests aren't detected, which is disappointing. I think i'll need to focus on that for today, i'll move on tomorrow.
Let's be honest here, TDD is not necessary here, but i'll learn pytest aside. I'll drop try/except, i think that my code can treat just enough exceptions like this and I'll move on to the last functionnality of this step: the search for a book, by title or by author.

![Sans titre](https://github.com/Khabibulix/Mono-Python/assets/80721211/41e6b096-c9de-48ce-85b4-0db5765f34e2)

This is NOT the optimal solution, and NOT the most performant, but it's good enough for now. And working.

Next step is to move on into a setup with input/output, an array is not an option anymore. I want a text file stocking all of my data.

### 05/06/2023

Currently working on I/O. I am encountering some problems because i close my file quite brutally and i can't add or delete some stuff. Code is not working yet, don't know if i need to put all my code into a try/finally block to avoid errors. I'll debug tomorrow, i think it is a big step for today.

### 06/06/2023

I made some tests, it didn't seem to work until i found a logical bug. I was displaying the list and not the file. Now i'm working on the output itself and it seems to work. However, the file is making some strange writing, i'll need to figure out why.

![Sans titre](https://github.com/Khabibulix/Mono-Python/assets/80721211/494a35b6-372e-4bea-88b7-37463ad1aec4)

The consulting function is almost complete, i'll just need to pretty print all of this, without the "[]", it shall not be a problem.

### 07/06/2023

Deleted all references to the original list, which is no longer needed. Working on the suppression function, the app is now able to select correctly the book which will be deleted later. Just wondering if my multi loops setup will be efficient later when the app will get bigger... 

Almost all core functions are now complete and functionnal. I'll need to secure my code before moving on.

### 08/06/2023

Deletion function is now functional and a little more secure with error handling. The next step is to continue with the searching function. I want to make my all code POO friendly. The more simple it is, the less time i will spent on maintenance.

### 09/06/2023

All my app is now working and have all CRUD options, including update that i added today. The next step is to make it working while using the POO before making it into a GUI. I have a Library class, where we can add, update, delete or search, each Library will have an owner later on. This will make me gain some time.

### 10/06/2023

POO is complete, files are now separated as i like it. I'll write some tests for my Library class using mocking, i want to be sure that it will works whatever the context will be.

### 12/06/2023

Currently working on testing my application using pytest mocking. I raised a strange behaviour while testing. My adding_book function does not add to my output file, at least not when i'm testing it, which is strange. Maybe my first bug? I'll need to search about it while moving on.

### 13/06/2023

Problem with Git is fixed, but i didn't understand why, i'll need to relearn Git. Wrote a new test to check my output file path, because it's causing me troubles. My tests on the Library class are not advancing in the right direction yet.

## Step 2: GUI

### 14/06/2023

Moving on to next step, i made my Tkinter setup and a simple design for my application.

![Sans titre](https://github.com/Khabibulix/Mono-Python/assets/80721211/6bef68c6-0343-47c9-a8fd-5b681f8deeb0)

A week will be sufficient for coding that, maybe one or two days more to fix display bugs.

### 15/06/2023

Today, i only made some layout, Tkinter is easy to work with. Below is what I managed to do, it is quite ugly but i'm proud of my placement, the code is not too redundant which add in clarity:

![Sans titre](https://github.com/Khabibulix/Mono-Python/assets/80721211/7ec3e760-60d6-4276-982e-ffcf5648c257)

### 17/06/2023

Working on search bar, i'm encountering some issues. I'm thinking about the bar's width which is exceeding the container's width, don't know why but i'll fix it.

### 18/06/2023

Working on layout, i hardcoded my bar's width, which was the issue of yesterday. Today, i'm struggling with my buttons, i want a nice horizontal menu but i don't have any weapons like CSS Grid or Flexbox. I don't know yet how to dispose my containers how i want it. Here is where i am currently:

![Sans titre](https://github.com/Khabibulix/Mono-Python/assets/80721211/5c8bc9a6-15ef-43f2-9773-8ef7787a9cb0)

I'm happy that the output file is displayed correctly for now.

I'll begin with the adding button, here is how i want the app to work for this button:

![Sans titre](https://github.com/Khabibulix/Mono-Python/assets/80721211/626036c1-4171-4205-b423-8b1c2293360b)

My function is technically correct, but the app is not "waiting" for my click. It occured when the app is launched which is NOT what i wanted. I choosed to make my keybinding with button.bind() instead of button(command=button_function) and it is working perfectly. My app is now correctly checking if the input is working, i can now continue.

### 19/06/2023

Today i linked my GUI with my adding_button. It is now working, i can modify the content of the text file, but there is a problem. I keep on adding my book multiple times, i think this is because i call my library.adding_method three times in total, i'll need to find a solution that meets my needs and Python's:
![Sans titre](https://github.com/Khabibulix/Mono-Python/assets/80721211/7ac977e7-2c63-4615-8fa0-b3d0885a21d7)

### 21/06/2023

I found a way to write only once the user input, i stocked my function in a variable like this:

![Sans titre](https://github.com/Khabibulix/Mono-Python/assets/80721211/5c3c4fcf-5c31-4f9e-9668-35d3eedbea41)

I'm only grabbing the return value for my function, my adding function is working and the content of the file is displayed kinda dynamically.

I'm encountering issues with the deletion method. I wanted the user to enter the correct name for the book which will be deleted, but entering the number will be sufficient, and less painful for the user. I'll correct it tomorrow.

Currently, i'm trying to make my deletion_method to work. My stack trace is pretty nasty, i don't understand why i can't grab correctly the line of the book that i want to be deleted. Maybe i'm missing something or maybe i need a quick fix on how to manage files with readlines(). Is this an array? Another data structure? Don't know what i'm working with, it's enough for today...

![Sans titre](https://github.com/Khabibulix/Mono-Python/assets/80721211/3737302c-3e1f-488b-b7e2-e1812de40147)

### 22/06/2023

I'm stuck, I don't understand my mistake in my deletion method. I'm currently printing the length of my output_file to see if the number in my user input is included, but the length seems arbitrary, sometimes of 9, sometimes of 0, even if i'm not altering the file.

![Sans titre](https://github.com/Khabibulix/Mono-Python/assets/80721211/4df30ff0-6393-46be-828d-4f201d1089f0)

Most of the time i'm not passing the if check when i compare it to my file length... I'm full time on debugging mode today, i don't see where the mistake is for now. Here is my print trace for the code above:

![Sans titre](https://github.com/Khabibulix/Mono-Python/assets/80721211/5f591ea2-d418-4836-9368-30fcc3194e57)

### 25/06/2023

My deletion method is working. I added two tests to make sure that it stays this way. I'll need to add the method into the GUI, this is the last step for this button.

### 26/06/2023

Deletion is now fully implemented, i'm working on my updating right now. This is the same process as deletion except that we are asking three times an input to the user which is not very nice of us. Maybe i can code a system which will make it possible to: 
<ol>
<li>Click on the book that we want to update</li>
<li>Modify the book</li>
<li>Click on update button</li>
</ol>

This will be a lot less painful, i'll need to check if this is possible in Tkinter and how to do it, but this is not the functionality the most urgent.

### 27/06/2023

I'm getting to the end of the GUI step, i just need to finish the quit button and the search button and it will be good enough. Today, i practiced Regular expressions to make sure that my input is correct and to catch errors correctly. The behaviour is quite normal, tomorrow, i'll need to write some tests for my update method and to work on search method.

Next i'll be learning Django to make my web app.

### 28/06/2023

I've made searchs about converting my Tkinter project into a Django project but, if i'm listening to this reddit feed, it's not a good idea: <br>
https://www.reddit.com/r/learnpython/comments/apds22/how_can_i_convert_my_tkinter_gui_application_into/

I'll be moving on to Django learning from now, i'll come back when i'll know just enough to continue.

Today, i finished the GUI, the quit button is OK, i made a quick hunt about unused variables and deleted search_method which was useless in this context.

