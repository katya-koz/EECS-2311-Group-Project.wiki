
### **Table of Contents**
- [How to use](#how-to-use)
- [Folders and Organization](#folders-and-organization)
- [Architecture](#architecture)




## How to use 
Pawfect Pairs is a designed to enable prospective dog adopters to view and like dogs. Upon opening, to sign up, press username and password credentials and enter the sign up button. 
 Then enter the credentials again and press log in!

![image](https://github.com/Isaiahak/EECS-2311-Group-Project/assets/69654009/705a6ec0-6063-41e2-98e8-8a8f95c93336)


Next you can peruse, like and pass between the dogs. You may also undo your previous pass or like by clicking on the green button on the top right. 

![image](https://github.com/Isaiahak/EECS-2311-Group-Project/assets/69654009/9b90bf1a-03b6-43a7-ba02-358479ec9382)

Your liked dogs appear as so: 
![image](https://github.com/Isaiahak/EECS-2311-Group-Project/assets/69654009/661b0ad7-16ee-42da-af9e-88748519152d)

You may unlike a liked dog if you wish. You can also see the number of liked dogs at the top.

You can also view a poster and their dogs like so, 
![image](https://github.com/Isaiahak/EECS-2311-Group-Project/assets/69654009/15dc8b86-e44a-411b-b482-ab560e434138)


And can also select user preferences here, 
![image](https://github.com/Isaiahak/EECS-2311-Group-Project/assets/69654009/b729c2e2-2d79-427c-8d9b-3aa85c50f05e)


Once you've liked all dogs you will see the following, 

![image](https://github.com/Isaiahak/EECS-2311-Group-Project/assets/69654009/0e65b0dd-249e-4b88-9cd4-95e81624151a)

Apart from the main interface, Pawfect pairs have multiple additional features:

Users can also book, cancel and reschedule appointments with dogs
![image](https://github.com/Isaiahak/EECS-2311-Group-Project/assets/69654009/7da2d809-a3dd-4b0b-92a8-3279be3460d5)
![image](https://github.com/Isaiahak/EECS-2311-Group-Project/assets/69654009/c2f89147-9e66-4edf-ba8b-1ba38a53b492)


Sponsor a dog
![image](https://github.com/Isaiahak/EECS-2311-Group-Project/assets/69654009/3cd0bdbd-56b1-4ba5-83be-085d601d82e6)
![image](https://github.com/Isaiahak/EECS-2311-Group-Project/assets/69654009/004c1da8-31c0-473d-b885-878f47c7c2dd)
![image](https://github.com/Isaiahak/EECS-2311-Group-Project/assets/69654009/0a3102f3-27e9-4a15-8562-190074fe4baa)

Adopt dogs
![image](https://github.com/Isaiahak/EECS-2311-Group-Project/assets/69654009/b680a3a3-aafb-4302-aba2-6ac704ba69e1)
![image](https://github.com/Isaiahak/EECS-2311-Group-Project/assets/69654009/324efd70-5ace-4945-bfe3-4e4c62be6850)

Rate poster
![image](https://github.com/Isaiahak/EECS-2311-Group-Project/assets/69654009/58377a1b-3a38-426e-8dbb-e302cf3e9695)
![image](https://github.com/Isaiahak/EECS-2311-Group-Project/assets/69654009/828db27f-bda3-4acd-84ed-596648a0f1c3)

Change username
![image](https://github.com/Isaiahak/EECS-2311-Group-Project/assets/69654009/3113abaf-4458-41d9-90f9-c4680beb1dcb)

And sign out
![image](https://github.com/Isaiahak/EECS-2311-Group-Project/assets/69654009/b4d315ce-cc46-4923-b332-5b9b9a567c91)



## Folders and Organization


In our github for this application, we have five main folders and one file on our main branch:

Packages:
* ITR 3:
> * Deliverable 2 slideshow
> * UML Diagram
> * Planning Document
* ITR 2:
> * Deliverable 1 slideshow
> * UML Diagram
> * Planning Document 
> * Updates document containing updates from this iteration
> * Shortened video interview with customer
* ITR0:
> * ITR0: the document contains the intro for this package
> * Interview_EECS2311_ITR0.pdf: contains the link of the interviews we had with our two customers
> * Planning Document: the document that includes our team’s vision statement and user stories.
* ITR1:
> * ITR1: this document contains the intro for this package.
> * UML Diagram - EECS2311.pdf: this document contains a UML diagram that describes the structure of our project.
* Meeting Logs:
> * Meeting Logs: this document contains the intro for this package
> * Log.txt: this document contains a meeting/working log of our team/each member that is constantly being updated.
* Pawfect Pairs:
> * src:
> > * backend: 
> > > * dog: contains crucial components related to the dogs and their  characteristics in our application. 
> > > * poster: contains codes related to the dog poster part of the application
> > > * tag: contains codes related to tags that are to be added to the dogs
> > > * user: contains codes related to user management.
> > * guicontrol: contains the GUI component that controls the behaviour of the user interface related to dog profiles.
> > * guilayout: contains the GUI component for handling user login, managing various scenes related to dog and poster profiles, and representing user profiles. Images of dogs are also included here.
> > * lib: contains the libraries we need for our application. Specifically JavaFX and its jar files.
> * Test/backend/dog: contains some testing files for our code

File:
* README.md: this file contains the instruction of how to run our application.

Major Source Code Files:
* Attribute.class
* Breed.class
* Dog.class
* DogList.class
* EnergyLevel.class




## Architecture
The iteration 1 architecture sketch and iteration 2 UML diagrams can be viewed in the following links. 

https://lucid.app/lucidchart/fb4932be-8559-4b62-8f66-adfd7b8a6d0a/edit?viewport_loc=-1732%2C-1919%2C6507%2C3593%2C0_0&invitationId=inv_6b2bb8e9-669e-420d-b6d5-6ad9f2dd9716

https://lucid.app/lucidchart/de8647f7-5f05-497b-8531-29ee26e8938f/edit?viewport_loc=-1015%2C-176%2C2869%2C1327%2C0_0&invitationId=inv_4bae584d-ff4c-43fa-8df0-e71436bbf9ae 

![image](https://github.com/Isaiahak/EECS-2311-Group-Project/assets/97921328/bd935d4f-4067-4743-8e15-ef796d9ced87)
![image](https://github.com/Isaiahak/EECS-2311-Group-Project/assets/97921328/2b790623-3c85-4da3-9dd2-f44575e67d60)

## User Stories
Updated user stories can be found here

https://docs.google.com/spreadsheets/d/1Dq8ehBI6wbeJzSBOjgHPSfc11V772wXSgLKp8zOfzGU/edit#gid=305809934

## UML

https://lucid.app/lucidchart/9468ce1b-8f0f-4dca-97df-480188da5da6/edit?viewport_loc=-910%2C-1196%2C3212%2C1320%2C0_0&invitationId=inv_e196f7a8-9830-4a0f-b2af-77aa938ee63b
