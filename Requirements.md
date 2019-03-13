## Glossary

* **_Account:_** _A set of information related to application and different for each user_

* **_Admin User:_** _A person who is responsible for system sustainability and management in general_
* **_Annotation:_** _A feature that allows users to attach some explanatory content to items_
* **_Availability:_** _Application must be accessible from different platforms_ 
* **_Communication:_** _Interaction between users inside application by sending message_
* **_Guest User:_** _A person who does not have an account and have restricted access to the application_
* **_Language Dashboard:_** _A part of profile page which contains names of languages being learned by the user and progress bar_
* **_Learning Material:_** _A set of exercises related to a language_
* **_Profile:_** _A page specific for each user and has user related information_
* **_Recommendation:_** _A suggestion system for users to add new learning materials_
* **_Reliability:_** _System must have secure the database and be prepared for any type of incident_
* **_Scalability:_** _The ability of the application to handle a growing number of users_
* **_Search:_** _A tool to help the users find the relevant contents for given input words in the application_
* **_Security:_** _Protecting user information and assuring unique username policy_
* **_Settings:_** _A set of choices specific to each user_
* **_Sign In:_** _Entering to the application by providing correct email and password_
* **_Sign Up:_** _Creating an account to be a member of application_
* **_User:_** _A person that interacts with the application_

## Functional Requirements
* ### 1. User Requirements
<ul>
<details>
<summary><strong>1.1. User Types</strong></summary>

* **1.1.1 Guest Users**
  * **1.1.1.1.**  Guest users shall be able to sign up anytime in the site.
  * **1.1.1.2.**  Guest users shall be able to see a tutorial on each language.
  * **1.1.1.3.**  Guest users shall be able to view user profile pages with limited information such as their learning progress, when users started their courses, etc.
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
  * **1.1.3.1.** Users shall be able to view the progress of the other users that are interacted with through a writing assignment or communication mechanism(message).
  * **1.1.3.2.** Users shall be found on the search bar. 
  * **1.1.3.3.** Users shall be able to learn as much new languages as they want. 
  * **1.1.3.4.** Users shall post comments to writing materials that they receive from student users.
  * **1.1.3.5.** Users shall be able to annotate writing exercises.
  * **1.1.3.6.** Users shall be able to select a language to learn.
  * **1.1.3.7.** Users shall be able to learn multiple languages simultaneously.
  * **1.1.3.8.** Users shall be able to select another user for assigning the writing exercise to be evaluated.
  * **1.1.3.9** Users shall be able to use materials which are presented for their current level and materials from previous levels.
  * **1.1.3.10** Users shall be able to see their completed tasks, number of wrong-correct answers, completed percent of the course.
  * **1.1.3.11** Users shall be able to search the content they are looking. This can be an expert or a language specific writing on a topic.
  * **1.1.3.12** Users shall be able to annotate images and texts.
  * **1.1.3.13** Student users shall be able to post comments to other users.
  * **1.1.3.14** Student users shall be able to rate other users according to a user's expertise, communication skills and timing.
  * **1.1.3.15** Users shall be able to a learner and an expert simultaneously.
  * **1.1.3.16** User can select one of the materials he prefers to do.
  * **1.1.3.17** User can select the expert who will review his writing exercise.
  * **1.1.3.18** User can see the notifications after he logs in.
</details>
<br>

<details>
<summary><strong>1.2. Authentication</strong></summary>

* **1.2.1. Sign Up**
  * **1.2.1.1** The users shall be able to sign up by providing a unique username, an appropriate password and a valid email any time.
  * **1.2.1.2** The users shall be able to sign up via Facebook.

* **1.2.2. Sign In**
  * **1.2.2.1** The users shall be able to sign in anytime by using username-password pair or email-password pair.
  * **1.2.1.2** The users shall be able to sign in via Facebook if they signed up via Facebook.

</details>
<br>

<details>
<summary><strong>1.3. Profile</strong></summary>

* **1.3.1. Personal Information**
  * **1.3.1.1** The users shall have a profile page.
  * **1.3.1.2** The users shall complete the profile by providing necessary informations such as name, surname and contact information. If a user possesses any experience with a language such as native, expert, beginner, etc, this information will also be appeared on the profile page.
  * **1.3.1.3** The users shall be able to load a profile picture.

* **1.3.2. Language Dashboard**
  * **1.3.2.1** The users shall be able to add new languages to learn.
  * **1.3.2.2** The users shall be able to check his/her progress on each language he/she started to learn.
  * **1.3.2.3** The users shall be able to drop any language course they started.

* **1.3.3. Settings**
  * **1.3.3.1** The users shall be able to change notifications preferences.
  * **1.3.3.2** The users shall be able to change their passwords.
  * **1.3.3.3** The users shall be able to delete their accounts permanently.

</details>
<br>

<details>
<summary><strong>1.4. Communication</strong></summary>
<br>

* **1.4.1.** The users shall be able to send messages to each other if the receiver user accepts the sender's message.
* **1.4.2.** The users shall get notifications when they get a message from other users if they have chosen to get notifications.
* **1.4.3.** The users shall be able to block other users if they don't want to receive messages from them.

</details>
<br>

<details>
<summary><strong>1.5. Recommendation and Contribution</strong></summary>

* **1.5.1.** The users shall be able to add new learning materials to the website/Mobile app.
* **1.5.2.** The users who are on advance level or above advance level on the target language shall be able to approve other users' requests to add new learning materials to target language. If they do not see fit the contents they shall be able to reject contents which are presented.
* **1.5.3.** The users shall be able to recommend new learning materials to the website/Mobile app.
* **1.5.4.** Multiple users who are on advance level or above advance level on the language that the material presented shall be able to vote for the material.

</details>
<br>

</ul>

* ### 2. System Requirements
<ul>

<details>
<summary><strong>2.1. Search</strong></summary>
<br>

* **2.1.1.** System shall provide a search algorithm through keywords and show the related content.
* **2.1.2.** System shall provide semantic search by an algorithm that selects materials by topic, type, difficulty and scope, and show the related content.

</details>
<br>

<details>
<summary><strong>2.2. Recommendation</strong></summary>
<br>

* **2.2.1.** System shall recommend experts, writing contents, learning materials, etc. 

</details>
<br>

<details>
<summary><strong>2.3. Annotation</strong></summary> 
<br>

* **2.3.1.** System shall support the W3C Web Annotation Data Model. 

</details>
<br>

<details>
<summary><strong>2.4. Account</strong></summary>
<br>

* **2.4.1.** System shall have a hide option to allow users to disable sharing functionality of their profile pages.


</details>
<br>

<details>
<summary><strong>2.5. Learning Material</strong></summary>
<br>

* **2.5.1.** System shall have learning materials for English, French, German and Spanish languages and if any new language is added, new materials will come along with the addition.

</details>
<br>

<details>
<summary><strong>2.6. Notifications</strong></summary>
<br>

* **2.6.1.** System shall send notifications to the user when the user gets a message, a feedback from an expert or a comment about herself/himself.

</details>
<br>


</ul>

## Non-Functional Requirements
<ul>
<details>
<summary><strong>1. Availability</strong></summary>
<br>

* **1.1 The system shall have a Web application that supports:**
  * 1.1.1.  Chrome browser version 63 and up.
  * 1.1.2.  Firefox browser version 58 and up.
  * 1.1.3.  Opera browser version 50 and up.

</details>
<br>

<details>
<summary><strong>2. Security</strong></summary>
<br>

* **2.1** The system shall protect user passwords in a database using SHA-256 encryption.
* **2.2** The system shall block sources that send more than 5 requests per second, to prevent DDoS attacks.
* **2.3** The system shall check user queries against SQL injection attacks.
* **2.4** User account email shall be unique.
* **2.5** User account password shall be valid.

</details>
<br>

<details>
<summary><strong>3. Scalability</strong></summary>
<br>

* **3.1** The system should handle at least 5000 online registered users at any time.

</details>
<br>

<details>
<summary><strong>4. Reliability</strong></summary>
<br>

* **4.1** The database shall be backed up daily and weekly.
* **4.2** The system should have monthly maintenance period of 3 hours.
* **4.3** The system shall recover fully from a crash in at most 24 hours.

</details>
<br>

</ul>