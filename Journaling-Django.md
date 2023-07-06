## Django for Beginners projects

### 28/06/2023

Today i learned Django basics, i worked on my project structure and on what to commit. I assume it's not relevant to post admin infos, it's not really serious for a simple hello_world but it will be on a more advanced project. 

I learned about MVC and how Django organizes its source code:

![Sans titre](https://github.com/Khabibulix/Mono-Python/assets/80721211/9edc4d58-5fcd-4be9-b92d-d1c38271f280)

### 29/06/2023

I'm a little bit confused by my practice on <u>Django beginners</u>, i don't understand the need of two urls.py files, one in our app and another in our project... I am now able to display my first Hello World with Django, next i'll learn about templates.

### 30/06/2023

Currently learning best practices of committing secret keys to a Github repo with this site: <br>
https://shorturl.at/fpuQV

Templates tags in Django are syntaxically similar to Flask's, i think i remember the {%block content%}. For now, we'll be moving on to a more difficult project, with a database this time. I'm beginning to understand the Django setup and what it needs.

### 01/07/2023

Today, i'm learning about databases and playing with the admin login page.
![Sans titre](https://github.com/Khabibulix/Mono-Python/assets/80721211/da338e9d-f18e-4067-9831-b2de7c89e41a)

A model, after creation, should be registered. If not, the admin can't "access" the model. I learned about differents tests while following along with the second project. The next one, the blog will be more complex, i'll be dealing with CSS static files. I think i'll keep the structure to improve it next.

### 02/07/2023

Not much too say, i learned to link CSS and Django using templates. It's quite easy, but i copied the styling from the book. I'll make the project like i want when i'll be more fluent.

### 03/07/2023

Basic skeleton for blog is now complete, the final render is ugly but it's easy to fix. Learning about forms now, i understand more and more how Django works.

![Sans titre](https://github.com/Khabibulix/Mono-Python/assets/80721211/6646ac46-8bb9-4483-9901-9b9d82564293)

### 04/07/2023

Finishing CRUD for Blog Project, now attacking authentification. Tests for now are failing, i'll need to figure why later when i'll make the project for myself. Blog project is now finished, i'll be learning about custom user model next in a new project.

### 05/07/2023

First migration after custom user model raises error, i'll need to fix it before moving on:

![Sans titre](https://github.com/Khabibulix/Mono-Python/assets/80721211/f15808d2-5f56-430a-a0ea-352bd088c108)

https://shorturl.at/btBS7 made the job.

The project continues to explode, now, when i created my superuser, i'm raising this error:
![Sans titre](https://github.com/Khabibulix/Mono-Python/assets/80721211/0ae09e6d-c2f4-4da8-88a2-df18bd3f827c)

Don't know if that's the optimal solution but i deleted my migration files and my db and remade it from scratch. It's working now.

### 06/07/2023

Finishing one app, writing tests, i'm becoming more and more comfortable with Django. Beginning Bootstrap setup which is not my first concern for now.
