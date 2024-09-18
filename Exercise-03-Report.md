This assignment was about attaching a simple game on the Pico to a Firebase database. To create multiple, secure, users, we implemented an email login process. ADD HOW FIREBASE ADDITION WORKED HERE. In our micropython file, we added a prompt to the game script so that each user could log in before they played. 

WRITE A BIT ABOUT REST APIS HERE.

One of the challenges that we ran into was a corrupted version of micropython on the pico. As a fix, we nuked the flash and reuploaded micropython. The issue presented itself by saying that the urequest library was not available and the LED was also not turning on. We tried installing the urequest library independently but this actually called the requests library which is too large for the Pico and so the only fix was to reset the flash memory. This issue only presented itself after parts one and two.

[Demonstration Video](https://drive.google.com/file/d/1JzJvQMeMUqWs3e6AALABzCHDrI3-8ExW/view?usp=sharing)