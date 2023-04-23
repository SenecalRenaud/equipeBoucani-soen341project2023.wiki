## Story #1: As a Job Seeker, I would like to receive an email notification if I get accepted for an interview 

[Issue #2: Send emails when chosen for interview](https://github.com/Spiratatoe/equipeBoucani-soen341project2023/issues/2 "Send emails when chosen for interview")

**Story Points:** 5

* Reason: This is a simple action that can be done in one function only, but requires backend implementation


**Tasks:**
* Set up notifications to user's email address when an employer accepts them for an interview

**Acceptance criteria:**

User must get notification of acceptance within a reasonable amount of time (within a minute) of being accepted

**Risk:**

* The e-mail is sent to the incorrect address.

* Probability: Low since every user is linked to e-mail

* Impact: Big, user information would be given to the wrong person

* Countermeasures: Integration Testing, verify e-mail two different ways before sending e-mail

## Story #2: As a user, I'd like a way to create a profile page for Employers to see my info

[Issue #3: Profile page](https://github.com/Spiratatoe/equipeBoucani-soen341project2023/issues/3 "Issue 3")

**Story Points:** 8

* Reason: A profile page means each user is stored in the database with information and files

**Tasks:**
* [Issue #21: Create system for users to create accounts](https://github.com/Spiratatoe/equipeBoucani-soen341project2023/issues/21 "Issue 21")
* [Issue #22: Create system to store user info and files such as CVs](https://github.com/Spiratatoe/equipeBoucani-soen341project2023/issues/22 "Issue 22")
* Create employer view of these profiles where they can look without editing

**Acceptance Criteria:** 

* The user is able to create an account, sign in and view their profile information (data and files)

**Risk:**

* Employer can edit user/student profiles instead of only viewing them

* Probability: Low, the roles (employer/student/admin) are to be linked to every profile and verified when accessing profiles

* Impact: Big, user information leak and editing of personal information

* Countermeasures: Integration Testing, never be able to edit information from viewing page

## Story #3: As an employer, I would like to be able to post job applications for people to apply to.

[Issue #4: Implement Job Posting](https://github.com/Spiratatoe/equipeBoucani-soen341project2023/issues/4 "Issue 4")

**Story Points:** 6

* Reason: Job postings do not require files which makes it a simple process, but the action is restricted which adds complexity 

**Tasks:**
* Issue #4: Create Job Posting page with a form connected to the Backend
* [Issue #23: Integrate page into the Frontend](https://github.com/Spiratatoe/equipeBoucani-soen341project2023/issues/23 "Issue 23")
* [Issue #20: Add options to manage, edit and delete postings by Employers and Admin accounts](https://github.com/Spiratatoe/equipeBoucani-soen341project2023/issues/20)

**Acceptance Criteria:** 

**Risk:**

* Page gets incorrectly sent to the backend

* Probability: Medium, the storage of files and user data into Firebase and MySQL can be complex

* Impact: Medium, no data leak, but severe impact on usability of website

* Countermeasures: Integration Testing, test with dummy postings with different types of data and files

## Story #4: As a user, I'd like there to be a main page where I can then navigate to any other page on the platform

[Issue #5: Create Main Page](https://github.com/Spiratatoe/equipeBoucani-soen341project2023/issues/5 "Issue 5")

**Story Points:** 4

* Reason: The main page is simple and will only link to other pages, this does not require any backend so it is fairly simple

**Tasks:**
* Issue #5: Create main page (Frontend only) - DONE: [PR #15 from Jack](https://github.com/Spiratatoe/equipeBoucani-soen341project2023/pull/15 "PR: src folder - contains main page")
* [Issue #24: Create Backend and webapp structure linked to the database](https://github.com/Spiratatoe/equipeBoucani-soen341project2023/issues/24 "Issue 24") - Partially done: [PR #16 from Antoine](https://github.com/Spiratatoe/equipeBoucani-soen341project2023/pull/16 "Antoine webapp structure prototype: The entire project skeleton and working prototype")
* [Issue #23: Intergate main page with Backend](https://github.com/Spiratatoe/equipeBoucani-soen341project2023/issues/23 "Issue 23") - Partially done: [PR #18 from Jack](https://github.com/Spiratatoe/equipeBoucani-soen341project2023/pull/18 "PR: Frontend changes made previously modified to fit teams folder structure")

**Acceptance Criteria:** 

**Risk:**

* Main page displays incorrectly

* Probability: Low, the main page is simple and does not contain too much information

* Impact: Low, information displayed incorrectly (only esthetics)

* Countermeasures: Testing page on various devices

## Story #5: As a user, I'd like to be able to create and log into my account

[Issue #6: Implement user Login using Google authentication](https://github.com/Spiratatoe/equipeBoucani-soen341project2023/issues/6 "Issue 6")

**Story Points:** 8

* Reason: This is one of the core functionalities which requires the backend and frontend to communicate flawlessly

**Tasks:**
* Finalize login system choice
* [Issue #21: Set up account creation for employers and job seekers](https://github.com/Spiratatoe/equipeBoucani-soen341project2023/issues/21 "Issue 21")
* [Issue #10: Setting up relational database to at least store users' profiles and data](https://github.com/Spiratatoe/equipeBoucani-soen341project2023/issues/10 "Issue 10")
* Manually set up admin account(s)

**Acceptance Criteria:** 

**Risk:**

* Profiles/Accounts get stored incorrectly or do not get stored in the database

* Probability: Medium, two different databases are used with two different schemas

* Impact: Big, The site would be unusable

* Countermeasures: Integration Testing, manual testing

TBD if google login will be used.

## Story #6: As a user, I would like to be able to search for and apply to job postings

[Issue #7: Add a search filtering system for job postings](https://github.com/Spiratatoe/equipeBoucani-soen341project2023/issues/7 "Issue 7")

**Story Points:** 10

* Reason: This requires a distinction between employer and student (which means user profiles work), sorting and displaying items from database and uploading documents/applying to postings. This means 3 main requirements must be completed

**Tasks:**
* Create search system for postings
* [Issue #25: Create tag system for employers to add relevant tags to postings](https://github.com/Spiratatoe/equipeBoucani-soen341project2023/issues/25 "Issue 25")
* [Issue #29: User applying to posting and upload relevant document](https://github.com/SenecalRenaud/equipeBoucani-soen341project2023/issues/29)
* [Issue #7: Add a search filtering system for job postings](https://github.com/Spiratatoe/equipeBoucani-soen341project2023/issues/7 "Issue 7")

**Acceptance Criteria:** 

**Risk:**

* Search bar does not search or shows irrelevant postings

* Probability: Low, searching through the database and displaying postings is simple

* Impact: Medium, users would not be able to sort the postings

* Countermeasures: Integration Testing, manual testing

## Story #7: As a user, I want to be able to access all website features and functions without encountering any bugs or errors, so that I can have a seamless user experience.

**Story Points:** 10

* Reason: This user story is complex and requires extensive testing and bug-fixing to ensure all website features are functioning seamlessly without any errors or bugs.

**Tasks:**
* Conduct thorough testing of website functions and features.
* Identify and resolve any bugs or errors that are found.
* Test the website's compatibility with different browsers and devices.
* Optimize website performance to ensure fast loading times.
* Implement automatic error reporting for faster bug resolution.

**Acceptance criteria:**

* All website functions and features are working seamlessly without any errors or bugs.
* The website loads quickly and is compatible with different browsers and devices.

**Risk:**

* There is a risk that some bugs or errors may go undetected, which could affect the user experience.

* Probability: Moderate, as extensive testing will be conducted, but it is impossible to catch all bugs.

* Impact: Moderate to high, as even minor bugs can negatively affect the user experience and lead to frustration and user churn.

* Countermeasures: Conduct frequent testing and bug-fixing, implement automatic error reporting, and monitor user feedback to detect and resolve any issues as quickly as possible.