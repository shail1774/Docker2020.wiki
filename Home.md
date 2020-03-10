Step1: Creating Tomcat Docker Image ( Dockerfile)
Step2: Build the Image
Step3: Publishing to Docker ( So that you can reuse my image)
Additional: How can you download and reuse this image
Step4: Starting the Container from the Tomcat Docker Image
Step5: Access the Sample Web Application Deployed already
Commands to Manage your Docker Tomcat Container

Creating a DockerFile – Docker Tomcat Image
Inside the workspace,  we are going to create a Dockerfile with the following content

Note*: Dockerfile must start with ‘D’ as upper case.


[root@localhost tomcat]# pwd
/opt/docker/tomcat

[root@localhost tomcat]# ls -lrt
total 4
-rw-r--r--. 1 root root 484 Mar 10 18:41 Dockerfile
[root@localhost tomcat]#

[root@localhost tomcat]# cat Dockerfile
FROM centos

MAINTAINER Shailesh

RUN mkdir /opt/tomcat/

WORKDIR /opt/tomcat
RUN curl -O https://downloads.apache.org/tomcat/tomcat-8/v8.5.51/bin/apache-tomcat-8.5.51.tar.gz
RUN tar xvfz apache*.tar.gz
RUN mv apache-tomcat-8.5.51/* /opt/tomcat/.
RUN yum install java-1.8.0-openjdk.x86_64 -y
RUN java -version

WORKDIR /opt/tomcat/webapps
RUN curl -O -L https://github.com/AKSarav/SampleWebApp/raw/master/dist/SampleWebApp.war

EXPOSE 8080

CMD ["/opt/tomcat/bin/catalina.sh", "run"]

###########################
Here

MAINTAINER – Who Crate and manage this container image

FROM – What is the base image, we are going to use to host our container. you can either use a minimal OS image like CentOS, Alpine or you can create your own from the scratch by mentioning SCRATCH as a value to this.

RUN – Commands to Run to make the image( the future container) in the way you want

EXPOSE Do you want your image or application in the image to expose any port to the external world or at least to the host.  For example if you are building Apache HTTP server image you can EXPOSE port 80, In our case it is 8080

CMD The Default Command of the container which gets created using this image.  Every Container must have a Default Command. the Container would run as long as the Default Command is running.

ADD or COPY The files you want to copy into the container from your host.

WORKDIR Define a workspace where the upcoming (or) following set of commands/instructions  should be executed in

Here you can see we have used WORKDIR twice, One is to execute set of commands on the TOMCAT_HOME/CATALINA_HOME  another WORKDIR is to download the Sample Application WAR file and deploy the war into Docker Tomcat Container.

###############################
Build the Docker Tomcat Image
#docker build -t shail1774/tomcat_new .

But why did I name my image as “shail1774/tomcat_new” instead of  just Tomcat8

Here saravak is my Docker Login Name / Docker User Name.

It is always recommended to Name the image you are creating with your Docker User Name, So that when you are publishing the Image to Docker hub. ( A Central Shared Repository) it would be easy and People across the world can just download your image by specifying the same Name that you have set.

For Example, If you want to download this image, you can simply use docker pull shail1774/tomcat_new Thats all.

So when you create your images, Please make sure you use your Docker Login Name.
########################
Publish or Push the image to DockerHub
#docker login
# docker push shail1774/tomcat_new
######################
How to download this Docker Tomcat Image?

#docker pull shail1774/tomcat_new
#docker image ls

[root@localhost docker]# docker image ls
REPOSITORY             TAG                 IMAGE ID            CREATED             SIZE
shail1774/tomcat_new   latest              861935568ab9        6 minutes ago       506MB
shail1774/tomcat       latest              c6914c52a4fe        11 minutes ago      1.94GB
centos                 latest              470671670cac        7 weeks ago         237MB

Once you have downloaded this image, This image would be available in your local image repository.
##########################
Run Docker Tomcat image as a container.

[root@localhost docker]# docker container run -it -d --name tomcat-new -p 8081:8080 shail1774/tomcat_new
ff9a258aeed9dce90bb367d928b58ebfdae95a7822d8233833cd6c9cff318ce0

Here

-it: to enable Interactive Session/SSH to get into the container at a later point in time

-d: Run the container in the background (always recommended)

--name: name your container

shail1774/tomcat_new: the Image used to create this container. the Image instantiated as a container

-p 8081:8080:  Forwarding the Container port 8080 to Host 8081

##########################

[root@localhost docker]# docker container ls
CONTAINER ID        IMAGE                  COMMAND                  CREATED             STATUS              PORTS                    NAMES
ff9a258aeed9        shail1774/tomcat_new   "/opt/tomcat/bin/cat…"   8 seconds ago       Up 7 seconds        0.0.0.0:8081->8080/tcp   tomcat-new
[root@localhost docker]#
##################################

Access the Deployed/Built-In SampleWebApp

http://localhost:8081/SampleWebApp

