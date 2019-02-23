## Functional Requirements
* ### 1. User Requirements
    * **1.1 Guest Users**
        * 1.1.1.  Guest users shall be able to sign up anytime in the site.
        * 1.1.2.  Guest users shall be able to see a tutorial on each language.
        * 1.1.3.  Guest users shall be able to view experts home pages.
        * 1.1.4.  Guest users shall be able to see options to sync with Linkedin, Facebook, etc.
        * 1.1.5.  Guest users shall be able to use search mechanism. 
    * **1.2 Admin Users**
        * 1.2.1.  Admin users shall be able to block or remove any registered user.
        * 1.2.2.  Admin users shall be able to view messages between any users.
        * 1.2.3.  Admin users shall be able to view any student users progress. 
    * **1.3 Registered Users**
        * 1.3.1. **Expert Users**
            * 1.3.1.1. Expert users shall be able to view student users learning progress.
            * 1.3.1.2. Expert users shall be able to communicate between each other and also between student users.
            * 1.3.1.3. Expert users shall be able to seen on the search. 
            * 1.3.1.4. Expert users shall be able to contribute new materials to the site.
        * 1.3.2. **Student Users** 
            * 1.3.2.1. Student users shall be able to
* ### 1. User Requirements
<ul>
<details>
<summary><strong>1.1. User Types</strong></summary>

* **1.1.1 Guest Users**
  * **1.1.1.1.**  Guest users shall be able to sign up anytime in the site.
  * **1.1.1.2.**  Guest users shall be able to see a tutorial on each language.
  * **1.1.1.3.**  Guest users shall be able to view experts' home pages.
  * **1.1.1.4.**  Guest users shall be able to see options to sync with Linkedin, Facebook, etc.
  * **1.1.1.5.**  Guest users shall be able to use search mechanism.
  * **1.1.1.6.**  Guest users shall not be able to start to learn a language.
  * **1.1.1.7.**  Guest users shall not post any comments. 
  * **1.1.1.8.**  Guest users shall not recommend learning material to be added.
 
* **1.1.2 Admin Users**
  * **1.1.2.1.**  Admin users shall be able to block or remove any registered user.
  * **1.1.2.2.**  Admin users shall be able to view messages between any users.
  * **1.1.2.3.**  Admin users shall be able to view any student user's progress.
 
* **1.1.3 Registered Users**
  * **1.1.3.1. Expert Users**
    * **1.1.3.1.1.** Expert users shall be able to view student users' learning progress.
    * **1.1.3.1.2.** Expert users shall be able to seen on the search. 
    * **1.1.3.1.3.** Expert users shall be able to learn new languages like student users. 
    * **1.1.3.1.4.** Expert users shall post comments to writing materials that they receive from student users.
    * **1.1.3.1.5.** Expert users shall be able to annotate writing exercises.

  * **1.1.3.2. Student Users** 
     * **1.1.3.2.1.** Student users shall be able to select a language to learn.
     * **1.1.3.2.2.** Student users shall be able to learn multiple languages simultaneously.
     * **1.1.3.2.3.** Student users shall be able to choose the expert for the writing exercises.
     * **1.1.3.2.4.** Student users shall be able to use both his/her level and lower level materials.
     * **1.1.3.2.5.** Student users shall be able to see his/her learning process.
     * **1.1.3.2.6.** Student users shall be able to search the content.
     * **1.1.3.2.7.** Student users shall be able to annotate writing exercises.
     * **1.1.3.2.8.** Student users shall be able to post comments for expert users.

</details>
<br>

<details>
<summary><strong>1.2. Authentication</strong></summary>

* **1.2.1. Sign Up**
  * **1.2.1.1** The users shall be able to sign up anytime.
  * **1.2.1.2** The users shall sign up by providing a unique username, an appropriate password and a valid email.
  * **1.2.1.3** The users shall be able to sign up via Facebook.

* **1.2.2. Sign In**
  * **1.2.2.1** The users shall be able to sign in anytime by using username-password pair or email-password pair they provided when registering.
  * **1.2.1.2** The users shall be able to sign in via Facebook if they signed up via Facebook.

</details>
<br>

<details>
<summary><strong>1.3. Profile</strong></summary>

* **1.3.1. Personal Information**
  * **1.3.1.1** The users shall have a profile page.
  * **1.3.1.2** The users shall complete the profile by providing necessary informations such as name, surname and contact information.
  * **1.3.1.3** The users shall be able to load a profile picture.

* **1.3.2. Language Dashboard**
  * **1.3.2.1** The users shall be able to add new languages to learn.
  * **1.3.2.2** The users shall be able to check his/her progress on each language he/she started to learn.
  * **1.3.2.3** The users shall be able to stop learning a language.

* **1.3.3. Settings**
  * **1.3.3.1** The users shall be able to change notifications preferences.
  * **1.3.3.2** The users shall be able to change their passwords.
  * **1.3.3.3** The users shall be able to delete their accounts permanently.

</details>
<br>

<details>
<summary><strong>1.4. Communication</strong></summary>
<br>

* **1.4.1.** The users shall be able to send messages each other.
* **1.4.2.** The users shall get notifications when they get a message from other users if they have chosen to get notifications.
* **1.4.3.** The users shall be able to block other users if they don't want to receive messages from them.

</details>
<br>

<details>
<summary><strong>1.5. Recommendation and Contribution</strong></summary>

* **1.5.1. Expert Users**
  * **1.5.1.1** The expert users shall be able to add new learning materials to the website.
  * **1.5.1.2** The expert users shall be able to approve student users' requests to add new learning materials.
  * **1.5.1.3** The expert users shall be able to decline student users' requests to add new learning materials.

* **1.5.2. Student Users**
  * **1.5.2.1** The student users shall be able to recommend new learning materials to the website.
  * **1.5.2.2** The student users shall take consent from a expert user of related language to add new learning materials.
  * **1.5.2.3** The student users shall be able to sent request to multiple expert users for any recommendation.

</details>
<br>

</ul>

* ### 2. System Requirements
<ul>

<details>
<summary><strong>2.1. Search</strong></summary>
<br>

* **2.1.1.** System shall be able to be searched through keywords and show the related content.
* **2.1.2.** System shall be able to be searched by topic, type, difficulty and scope, and show the related content.

</details>
<br>

<details>
<summary><strong>2.2. Recommendation</strong></summary>
<br>

* **2.2.1.** System shall recommend experts based on the level of the learner and scope of the specific writing content. 

</details>
<br>

<details>
<summary><strong>2.3. Annotation</strong></summary> 
<br>

* **2.3.1.** System shall support the W3C Web Annotation Data Model. 
* **2.3.2.** System shall provide image and text formatted annotation by users.

</details>
<br>

<details>
<summary><strong>2.4. Rating and Comment</strong></summary>
<br>

* **2.4.1.** System shall provide a rating and comment system for users.
* **2.4.2.** Ranking system shall include basic subjects such as timing. 

</details>
<br>

<details>
<summary><strong>2.5. Account</strong></summary>
<br>

* **2.5.1.** System shall have contact information of user.
* **2.5.2.** System shall hide the user information to guest users.
* **2.5.3.** System shall hide the user information to signed users if the information sharing is not allowed by the user.


</details>
<br>

<details>
<summary><strong>2.6. Learning Material</strong></summary>
<br>

* **2.6.1.** System shall have learning materials for every language and level.
* **2.6.2.** System shall have a mechanism to let learners to upload new learning materials to system with permission of an expert.

</details>
<br>


</ul>

## Non-Functional Requirements
* ### 1. Availability
    * **1.1 The system shall have a Web application that supports:**
        * 1.1.1.  Chrome browser version 63 and up.
        * 1.1.2.  Firefox browser version 58 and up.
        * 1.1.3.  Opera browser version 50 and up.
    * **1.1 The system shall have a Web application that supports:**

* ### 2. Security
    * **2.1 The system shall protect user passwords in a database using SHA-256 encryption.**
    * **2.2 The system shall block sources that send more than 5 requests per second, to prevent DDoS attacks.**
    * **2.3 The system shall check user queries against SQL injection attacks.**
    * **2.4 User account email shall be unique.**
    * **2.5 User account password shall be valid.**

* ### 3. Scalability
    * **3.1 The system should handle at least 5000 online registered users at any time.**

* ### 4. Reliability
    * **4.1 The database shall be backed up daily and weekly.**
    * **4.2 The system should have monthly maintenance period of 3 hours.**
    * **4.3 The system shall recover fully from a crash in at most 24 hours.**
