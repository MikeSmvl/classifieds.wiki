User Stories
=======================
* A [user story](http://searchsoftwarequality.techtarget.com/definition/user-story) is a tool used in Agile software development to capture a description of a software feature from an end-user perspective. The user story describes the type of user, what they want and why. A user story helps to create a simplified description of a requirement.
* On this page, we have documented our user stories and linked them to our milestones to be able to track their completion. Each user story is assigned to one milestone which can have multiple issues.

[User Story #1](https://github.com/MikeSmvl/classifieds/milestone/1) _(Registration and Sign in & password strength)_
--------
I would like to allow users to register and sign into the system, they should do it simply with an email. I am concerned about the security of their passwords, so we need to come up with a way to store passwords securely in the database and some requirements to enforce medium to strong passwords. In other words, the password length must be at least 8 characters long and should have a number and a capital letter. A password meter should be implemented to see the password strength.

[User Story #2](https://github.com/MikeSmvl/classifieds/issues/52) _(Browsing Categories)_
--------
I want the system to allow any user to browse classified items with ease. I believe that creating a hierarchy of categories and subcategories can solve this. A proper hierarchy should have more than 2 levels. For example, I like "Guitars", they should be a sub-category of items under the main category, which could be named something like "Musical Instruments". However, there are many sorts of guitars which should be separated to facilitate browsing, like "Acoustic Guitars" and "Electric Guitars".

[User Story #3](https://github.com/MikeSmvl/classifieds/milestone/6) _(Account Information)_
--------
As a returning user, I would like to see my postings when accessing my account information page. I believe that a list of all my ads linked to their pages will help solve this. A good list should have the title of the ad, be ordered by the date posted and only show the active listings. All posts that have been deleted should no longer show on the page.

[User Story #4](https://github.com/MikeSmvl/classifieds/milestone/7) _(Ad Posting Options & scripts)_
--------
As a user who will post ads, I want the "post an ad" feature to have more options for users to select from. I am sure that an option for the price, phone number, and email will be sufficient to have a complete posting component. Furthermore, any scripts cannot be used as ads. (ie: Injection) This is for security purpose of our website. 

[User Story #5](https://github.com/MikeSmvl/classifieds/issues/58) _(browsing categories and search)_
--------
As a user, I should be able to look for an item that is specific to a category. As an example, if I put music instruments and guitar as the subcategory, I should see guitar only. Nonetheless, I want to be able to search for a specific item on the website if the item is available. It should filter all the items and shows only the search items and return nothing if the item is not available.

[User Story #6](https://github.com/MikeSmvl/classifieds/issues/67) _(refactoring and clean up)_
--------
Most features are now implemented. The code should now be refactored before implementing any new features. The code should be review and refactored/enhanced if it is possible. Any line of code that is not pertinent should be removed from the project.

[User Story #7](https://github.com/MikeSmvl/classifieds/milestone/9) _(Documentation and search by description)_
--------
Nonetheless, a documentation for the software should be made. Furthermore, the search algorithms should be able to search for an item by description. 

[User story #8](https://github.com/MikeSmvl/classifieds/issues/77) _(Website security)_
--------
A hacker tried to hack the website by injection. The system should forbid such behaviour. A frontend regex that checks for script patterns should be enough to stop such attacks.

[User story #9](https://github.com/MikeSmvl/classifieds/issues/77) _(Case Sensitive Searching)_
--------
As a user, I would like to search for ads using any case (upper, lower) and find the right ads. A backend function that makes the search and ad titles all upper or lower case should be a good fix for this.
