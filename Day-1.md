sudo su

password (root @kali)-[/home/tenet]

ls (does least out the folder)

pwd (print the current)

mousepad sahika.txt

cat sahika.txt

rwx-U (read write execute for users)

rwx-G (read write execute for group)

rwx-O(read write execute for others)

chmod u+rwx,g+rwx,o+rwx (adding)

chmod u-rwx,g-rwx,o-rwx(reducing)

mkdir (make directory)

cd (change directory)

cd.. (are help for jump to previous directory/folder) 

ls -a: Display hiddden files. Hidden files starts with a period(.) at the beginning.

ls -l: Displays permission to files and directories also displays otheradditional information. including owner name,group,file size. and the time of last modification.

ls -la: Displays permissions to files and directories,including hidden files.This is a combination of the other two options. 



DAY2

** DOCKER**

  In DevOps,Docker is a platform that utilizes containerization to package and deploy applications. It allows developers to bundle their application code,runtime,system tools,libraries,and dependencies into a single unit called a container.
FROM alpine
run apk add-no-cache curl
CMD ["echo"' "Hello from Docker!]

docker build-t may-alpine-app
docker run my-alpine-app

docker build -t flask-app .
docker run -p 5000:5000 flask-app
1)mkdir myapp
2)cd myapp
3)touch Dockerfile
4)paste this code in Dockerfile

FROM python:3
WORKDIR /app
COPY./app
RUN

FROM python:
3WORKDIR / appCOPY
/ APPrun PIP INSTALL FLASKcmd
["python", "app.py"]
5)c reate app.py and paste the following content
from flask import Flask
app= Flask(_name_)

@app.rout("/")
defindex():
return "Hello, web from Docker!"

if_name_== "_main_":
app.run(host="0.0.0.0")

6)docker build -t flask-app.
docker run -p 5000:5000 flask-app 



DAY3

**GIT**
   Git it is a free and open-source distributed version control system used for tracking changes in source code during software development.it allows developers to collaborate on projects,manage different versions of their code and easily revert to previous states. Git is the most popular version control system and is considered the standard of software development. 

code
1) mkdir gitdemo
2) cd gitdemo
3) touch index.html app.css
4) git init
5) git add index.html or git add .
6) git commit -m 'Adding html and css'
7) rm index.html, touch app.js ans ls
8) git add .
9) git commit -m 'delete and update'
10) git log
11) git checkout "hash"
12) git branch

git config --list  git config --global user.name "My github username"
 git config --global user.email "My github Email"
 
1) docker container run -d --name nginx-1 -p 80:80 nginx

2) docker container ls

3) docker swarm init --advertise-addr=192.168.0.23

4) Copy the Swan command prompted!

5) Copy paste the swan command new instances

6) docker node ls
