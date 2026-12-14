# Okta User and Group Management

![Okta Admin Dashboard](screenshots/01-dashboard.png)

A hands-on identity and access management lab demonstrating how to create a user and a security group in the Okta Admin Console, then assign the user to the group.

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Tools and Technologies](#tools-and-technologies)
- [Prerequisites](#prerequisites)
- [Video Demonstration](#video-demonstration)
- [Lab Walkthrough](#lab-walkthrough)
- [Verification](#verification)
- [IAM Concepts Demonstrated](#iam-concepts-demonstrated)
- [Security and Cleanup](#security-and-cleanup)
- [Repository Structure](#repository-structure)
- [Skills Demonstrated](#skills-demonstrated)
- [Author](#author)
- [License](#license)

## Project Overview

This project documents a practical Okta administration workflow for managing a digital identity and organizing users by function or role.

The lab covers:

- Creating a user in Okta
- Searching and verifying the new user
- Creating a group
- Opening the group membership view
- Assigning the user to the group
- Confirming successful membership

The screenshot sequence represents each major step performed in the Okta Admin Console.

## Objectives

- Practice creating and managing users in Okta
- Understand the relationship between users and groups
- Apply group-based access administration
- Demonstrate a foundational IAM workflow
- Document each configuration step with a visual walkthrough
- Explain how groups can support least privilege and role-based access control

## Tools and Technologies

- **Platform:** Okta
- **Administration interface:** Okta Admin Console
- **Identity management:** Okta Directory
- **Security concept:** Group-based access control
- **Administration activities:** User provisioning and group membership

## Prerequisites

To repeat this lab, you need:

- An Okta tenant or Okta Preview/Integration trial environment
- Access to the Okta Admin Console
- A role that permits creating users and groups
- A test user name and email address
- A test group name

## Video Demonstration

Watch the video walkthrough of my Okta user and group management lab:

**Video:** 
(https://www.loom.com/share/61d29ab2effb4c1996715d401e692cd6)

## Lab Walkthrough

### 1. Open the Okta Admin Console

Sign in to Okta and open the Admin Console. The dashboard provides an overview of users, groups, applications, and directory activity.

![Okta Admin Console Dashboard](screenshots/01-dashboard.png)

### 2. Open the People directory

In the left navigation menu, expand **Directory** and select **People**.

![People directory](screenshots/02-people.png)

### 3. Create a new person

Select **Add person** to open the Add Person form.

Enter the required user information, such as:

- **First name**
- **Last name**
- **Username**
- **Primary email**
- **Activation method**

Save the user or save and add another person if more identities need to be created.

![Add Person form](screenshots/03-add-person.png)

### 4. Search for the new user

Use the People search field to locate the newly created user. Search by name, primary email, or username.

In this lab, the test user appears with **Password expired** status before activation or password setup is completed.

![Search for the new user](screenshots/04-find-user.png)

### 5. Open the Groups page

Under **Directory**, select **Groups**.

The Groups page lists existing Okta groups, including built-in groups such as **Everyone** and **Okta Administrators**.

![Okta Groups page](screenshots/05-groups.png)

### 6. Add a group

Select **Add group**.

![Add group button](screenshots/05-groups.png)

Enter a descriptive **Name** and, if needed, an optional **Description**. Select **Save**.

This lab creates a test group named **Demo Group**.

![Add group form](screenshots/06-add-group.png)

### 7. Confirm that the group was created

The new group should appear in the Groups list.

![Demo Group in the Groups list](screenshots/07-created-group.png)

### 8. Open the group's People tab

Select **Demo Group** and open the **People** tab.

Before assignment, the group should show that it has no members.

![Empty Demo Group](screenshots/08-empty-group.png)

### 9. Assign people to the group

Select **Assign people**. Search for the test user and use the plus button next to the user to add it to the group.

![Assign People dialog](screenshots/09-assign-people.png)

### 10. Verify membership

After assigning the user, return to the group's People tab. The test user should appear with an **Assigned** managed status.

![User assigned to Demo Group](screenshots/10-user-assigned.png)

The assignment can also be confirmed from the group assignment screen:

![Confirmed group membership](screenshots/11-confirm-group-membership.png)

<!-- ## Verification

Confirm that the lab is complete by checking the following:

- [ ] The test user appears in the **People** directory
- [ ] The test user has the expected activation or password state
- [ ] **Demo Group** appears in the **Groups** list
- [ ] **Demo Group** includes the test user on the **People** tab
- [ ] The membership shows as assigned or managed -->

## IAM Concepts Demonstrated

### Identity lifecycle

Provisioning creates a digital identity that can be authenticated and managed by an organization.

### Group management

Groups collect users into a shared administrative unit. They can represent teams, departments, job functions, or access needs.

### Group-based access

Applications and permissions can be assigned to groups instead of individual users. This reduces repetitive administration and helps prevent inconsistent access.

### Least privilege

Users should receive only the access required for their responsibilities. Group membership must be limited to approved roles and regularly reviewed.

### Role-based access control

RBAC uses roles or group membership to determine access. A common pattern is: **role or group → assigned permissions → authorized user**.

<!-- ## Security and Cleanup

- Remove test users and groups when the demonstration is complete
- Do not use a production tenant for unnecessary testing
- Review group membership before granting application or administrative access
- Use multi-factor authentication and administrator best practices
- Avoid placing sensitive tenant data in public repository screenshots
- Redact domains, email addresses, usernames, and other private information when needed -->

## Repository Structure

```text
.
├── README.md
└── screenshots/
    ├── 01-dashboard.png
    ├── 02-people.png
    ├── 03-add-person.png
    ├── 04-find-user.png
    ├── 05-groups.png
    ├── 06-add-group.png
    ├── 07-created-group.png
    ├── 08-empty-group.png
    ├── 09-assign-people.png
    ├── 10-user-assigned.png
    └── 11-confirm-group-membership.png
```

## Skills Demonstrated

- Okta administration
- User provisioning
- Group creation
- User and group lifecycle management
- Directory management
- Identity and access management fundamentals
- Technical documentation
- Screenshot-based process documentation

## License

This project is a personal lab and documentation portfolio project. Add a license if you plan to permit reuse of the repository contents.
