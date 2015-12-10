![](https://github.com/Lavanmark/BFQ/blob/master/ScreenShots/HomePage.png)
# Welcome to the BFQ wiki!

### **Description of our Project:**
The BFQ (Big Friendly Queue) is a simple queuing system for TAs to use to help control student traffic. 

### **Features:**
Our site allows Students and TAs to register for their class and login to view queues if they have an account.

![](https://github.com/Lavanmark/BFQ/blob/master/ScreenShots/Login.png)

![](https://github.com/Lavanmark/BFQ/blob/master/ScreenShots/Register.png)

TAs have the ability to start and stop the queue, empty the queue, send messages to all students on the queue, remove students from the queue, and get the next available student for help. 

![](https://github.com/Lavanmark/BFQ/blob/master/ScreenShots/TAonQueue.png)

![](https://github.com/Lavanmark/BFQ/blob/master/ScreenShots/MessageSender.png)


Students are allowed to add themselves to the queue and watch themselves progress through the queue until they are ultimately helped. They also can remove themselves from the queue and be notified of messages from the TAs.

![](https://github.com/Lavanmark/BFQ/blob/master/ScreenShots/StudentEntry.png)

![](https://github.com/Lavanmark/BFQ/blob/master/ScreenShots/OnQueue.png)

### **Database Schema:**
*     name: String,
*     username: {type: String, index: true, unique: true},
*     // index: true, unique: true
*     password_hash: String,
*     classkey: String,
*     perm: Boolean, // true is ta, false is student
*     timesInQ: Number 

The database is simple as it keeps track of a users name, username, password, classkey, permissions and times in the queue.
* Name: simply the users name for listing on the queue.
* Username: the username a user can log in with
* Password_hash: the password of a user that has been hashed
* classkey: a unique (to the class) key that identifies what class the user is in.
* Permissions: this denotes what level of permissions a user has. A TA has permissions because they can edit the queue, a student does not have permission because they can only add themselves.
* Times in Q: this keeps track of the number of times a student gets in the queue for help.

### **Future Work:**
As we grow, we plan to add more features to track student information and other statistics on a student level. We also plan to build other aspects of the interface that will let a TA monitor how much time they are spending with each student and how often that student visits. Students on the queue who visit often will show up in red while students who visit less often will show up green. 