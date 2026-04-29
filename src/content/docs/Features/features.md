---
title: Zephyr Features
description: Learn about features of Zephyr
---
# Zephyr glossary

This glossary provides definitions for key terms used in Zephyr Cloud.

---

## Core terms

### Test case  
A test artifact created for a specific test condition. It verifies a requirement or exercises a defined application behavior.

### Test library  
The location where test cases are created and stored. It is also known as a test repository.  

Any Jira space can act as a test library. Test cases are created and managed within a test library. You can share and reuse test cases across spaces to reduce duplication and improve reusability.  

Within a test library, organize test cases using folders, labels, or custom fields.

### Test script  
A defined sequence of steps and expected results used to execute a test case.  

Zephyr supports multiple formats:
- Step-by-step scripts  
- Behavior-driven development (BDD) using Gherkin syntax  
- Plain text scripts  

### Test cycle  
An ordered collection of test cases assigned to testers and environments.  

Test cycles help achieve specific testing goals, such as regression testing, build verification, or end-to-end testing.

### Test plan  
An artifact used to track testing progress across a release or version.  

You can associate multiple test cycles with a test plan to monitor progress in real time. Test plan fields are customizable and can include scope, risks, strategy, entry and exit criteria, and environments.

### Test execution result  
A record generated when a test case is executed.  

This record includes:
- Tester information  
- Execution date  
- Associated defects  
- Test environment  
- Execution status, such as passed or failed  

### Test environment  
An attribute of a test execution result that defines where testing occurs.  

It includes platform coverage such as operating systems, browsers, databases, and other configurations.

---

## Useful concepts

Zephyr Cloud integrates closely with Jira. This integration allows reuse of common Jira elements, such as spaces, users, and versions, which helps reduce duplication and maintain consistency.