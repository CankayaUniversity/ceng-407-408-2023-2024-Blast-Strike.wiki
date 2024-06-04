Link of Test Plan & Results: https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Blast-Strike/blob/main/BlastStrike_TestPlanandResults.pdf

# ÇANKAYA UNIVERSITY COMPUTER ENGINEERING
## CENG 408

### Test Plan Document & Test Results

#### GROUP 1
##### TEAM MEMBERS
- Zeynep Deniz DÖNMEZ 202011012
- Alperen Kaan SALT 201911052
- Mehmet Emir HOCAOĞLU 201911029
- Nadide SOLMAZ 201911056
- Seyit KOYUNCU 201911036

# Contents

## 1. [Test Plan, Test Design Specifications and Test Cases](#1-test-plan-test-design-specifications-and-test-cases)
1.1. [Introduction](#11-introduction)
- 1.1.1. [Version Control](#111-version-control)
- 1.1.2. [Overview](#112-overview)
- 1.1.3. [Scope](#113-scope)
- 1.1.4. [Terminology](#114-terminology)

- ### [1.2. Features to be Tested](#12-features-to-be-tested)
  - [1.2.1. User Operations](#121-user-operations)
  - [1.2.2. System Operations](#122-system-operations)
- [1.3. Features Not to be Tested](#13-features-not-to-be-tested)
- [1.4. Item Pass/Fail Criteria](#14-item-passfail-criteria)

- ### [1.5. References](#15-references)
- [1.6. Test Design Specifications](#16-test-design-specifications)
  - [1.6.1. User Operations (UO)](#161-user-operations-uo)
  - [1.6.2. System Operations (SYSO)](#162-system-operations-syso)

### 1.7. Test Cases

## 2. Detailed Test Cases
### 2.1. UO.RG.01
### 2.2. UO.RG.02
### 2.3. UO.RG.03
### 2.4. UO.RG.04
### 2.5. UO.RG.05
### 2.6. UO.RG.06
### 2.7. UO.RG.07
### 2.8. UO.RG.08
### 2.9. UO.LG.01
### 2.10. UO.LG.02
### 2.11. UO.LG.03
### 2.12. UO.LG.04
### 2.13. UO.LG.05
### 2.14. UO.LG.06
### 2.15. UO.DTH.01
### 2.16. UO.DTH.02
### 2.17. UO.SFR.01
### 2.18. UO.SFR.02
### 2.19. UO.SFR.03
### 2.20. UO.VFR.01
### 2.21. UO.VFR.02
### 2.22. UO.VFR.03
### 2.23. UO.VFR.04
### 2.24. UO.OFL.01
### 2.25. UO.OFL.02
### 2.26. UO.CL.01
### 2.27. UO.CL.02
### 2.28. UO.CL.03
### 2.29. UO.CL.04
### 2.30. UO.CL.05
### 2.31. UO.CL.06
### 2.32. UO.JL.01
### 2.33. UO.JL.02
### 2.34. UO.JL.03
### 2.35. UO.JL.04
### 2.36. UO.JL.05
### 2.37. SYSO.RTF.01
### 2.38. SYSO.RTF.02
### 2.39. SYSO.RTF.03
### 2.40. SYSO.RTF.04
### 2.41. SYSO.SPB.01
### 2.42. SYSO.SPB.02
### 2.43. SYSO.HPP.01
### 2.44. SYSO.HPP.02
### 2.45. SYSO.OMP.01
### 2.46. SYSO.OMP.02
### 2.47. SYSO.OMP.03
### 2.48. SYSO.OMP.04
### 2.49. SYSO.OMP.05
### 2.50. SYSO.OBP.01
### 2.51. SYSO.OBP.02
### 2.52. SYSO.OBP.03
### 2.53. SYSO.LLV.01
### 2.54. SYSO.LLV.02
### 2.55. SYSO.LLV.03
### 2.56. SYSO.HIC.01
### 2.57. SYSO.HIC.02
### 2.58. SYSO.HIC.03
### 2.59. SYSO.CD.01
### 2.60. SYSO.CD.02
### 2.61. SYSO.CD.03
### 2.62. SYSO.CD.04
### 2.63. SYSO.CD.05
### 2.64. SYSO.CD.06

## 3. Test Results
### 3.1. User Operations Test Results
### 3.2. System Operation Test Results


# 1. Test Plan, Test Design Specifications and Test Cases

## 1.1. Introduction

### 1.1.1. Version Control

| Version No | Description of Changes | Date          |
|------------|------------------------|---------------|
| 1.0        | First Version          | April 15 - 20, 2024 |
| 2.0        | Final Version          | May 24, 2024  |

### 1.1.2. Overview

In Blast Strike, the use cases and requirements outlined in the SRS and SDD document will be tested for backend process, body-pix segmentation model, body-pix model optimization, and GPS.

### 1.1.3. Scope

The test plan, test design specifications, and test cases are all included in the Test Plan Document. Applications' requirements and features are put to the test.

### 1.1.4. Terminology

| Acronym            | Definition                                                                 |
|--------------------|----------------------------------------------------------------------------|
| Android Operating System | The Android operating system is a mobile operating system that was developed by Google to be primarily used for touchscreen devices, cell phones, and tablets. |
| iOS Operating System     | iOS (formerly iPhone OS) is a mobile operating system created and developed by Apple Inc. exclusively for its hardware. |
| SDD                | Software Design Descriptions                                               |
| SRS                | Software Requirements Specification                                       |
| Body-Pix Model    | Deep learning model that accurately segment human bodies.                 |
| GPS               | Satellite based navigation system                                          |

## 1.2. Features to be Tested

This section identifies and briefly describes all the significant features that will be examined. A Test Design Specification will be appended to the end of this document for each significant feature.

### 1.2.1. User Operations

User Operations include operations that are authorized for both members and admins. These operations are explained in detail in the next sections.

### 1.2.2. System Operations

Systems’ important features are tested. Including, body segmentation, determining hit part from the user, optimization of the model and GPS features etc.

## 1.3. Features Not to be Tested

We have tested our features in the Android operating system, but we cannot test for the iOS operating system. We tested our features in different modules individually, we plan to test the features combined until the project demo.

## 1.4. Item Pass/Fail Criteria

The features listed in section 6 must be successfully implemented in order for our applications to be successful. If any of these features fails to function properly, the test will be considered as a failure.

## 1.5. References

1. Blast_Strike_SRS_Updated(408), March 23, 2024
2. Blast_Strike_SDD_Updated(408), March 23, 2024

## 1.6. Test Design Specifications

### 1.6.1. User Operations (UO)

#### 1.6.1.1. Subfeatures to be Tested
- **Register (UO.RG)**: Users can register to the applications with valid e-mail and password.

#### 1.6.1.2. Login (UO.LG)
- Users can log in to the applications with valid e-mail and password.

#### 1.6.1.3. Direct to Homepage (UO.DTH)
- Users can navigate to homepage of application.

#### 1.6.1.4. Send Friend Request (UO.SFR)
- Users can send and accept friend requests.

#### 1.6.1.5. View Friend Request (UO.VFR)
- Users can view friend requests that sent to him/her.

#### 1.6.1.6. Open Friend List (UO.OFR)
- Users can view their friend list.

#### 1.6.1.7. Create Lobby (UO.CL)
- Users can create lobby in the game.

#### 1.6.1.8. Join Lobby (UO.JL)
- Users can join the lobby in the game.

### 1.6.2. System Operations (SYSO)

#### 1.6.2.1. System Features to be Tested

- 1.6.2.1.1 **Take Real-Time Frame from Camera (SYSO.RTF)**: Take real-time camera frame continuously for body segmentation.
- 1.6.2.1.2 **Segment Player Body (SYSO.PB)**: Segment human body for understanding whether a player is hit or not.
- 1.6.2.1.3 **Determine the Hit Part of the Player (SYSO.HPP)**: Determine the hit body part of the player, such as the head or body.
- 1.6.2.1.4 **Optimization by Model Parameters (SYSO.OMP)**: Optimize the model by computation parameters.
- 1.6.2.1.5 **Optimization by Body Part Parameters (SYSO.OBP)**: Optimize the model by relisting the body parts parameters.
- 1.6.2.1.6 **Taking Latitude and Longitude Value from GPS (SYSO.LLV)**: Get users' latitude and longitude values from users’ mobile phone.
- 1.6.2.1.7 **Taking Heading Information from Camera (SYSO.HIC)**: Take direction of the camera from the compass of the users’ mobile phone.
- 1.6.2.1.8 **Calculating Distance Between Two Latitude and Longitude Values (SYSO.CD)**: The two latitude and longitude values are calculated in meters via haversine formula.

## 1.7. Test Cases

| TC ID   | Priority | Scenario Description                          |
|---------|----------|-----------------------------------------------|
| UO.RG.01 | H        | Enter valid member e-mail and valid password  |
| UO.RG.02 | H        | Enter valid member e-mail and invalid password|
| UO.RG.03 | H        | Enter invalid member e-mail and valid password|
| UO.RG.04 | H        | Enter invalid member e-mail and invalid password|
| UO.RG.05 | H        | Enter valid member e-mail and blank password  |
| UO.RG.06 | H        | Enter blank member e-mail and valid password  |
| UO.RG.07 | H        | Enter valid membership admin e-mail and valid password |
| UO.RG.08 | H        | Enter valid membership admin e-mail and invalid password |

| TC ID   | Priority | Scenario Description                          |
|---------|----------|-----------------------------------------------|
| UO.LG.01 | H        | Enter valid member e-mail and valid password  |
| UO.LG.02 | H        | Enter valid member e-mail and invalid password|
| UO.LG.03 | H        | Enter invalid member e-mail and valid password|
| UO.LG.04 | H        | Enter invalid member e-mail and invalid password|
| UO.LG.05 | H        | Enter valid member e-mail and blank password  |
| UO.LG.06 | H        | Enter blank member e-mail and valid password  |

| TC ID    | Priority | Scenario Description                              |
|----------|----------|---------------------------------------------------|
| UO.DTH.01 | M        | Users see the Home Page after successful login.   |
| UO.DTH.02 | M        | User cannot see the Home Page after successful login. |

| TC ID    | Priority | Scenario Description                                    |
|----------|----------|---------------------------------------------------------|
| UO.SFR.01 | M        | User enters valid username and clicks send button.      |
| UO.SFR.02 | M        | User enters valid username and clicks send button.      |
| UO.SFR.03 | M        | User enters blank username and clicks send button.      |
| UO.SFR.04 | M        | User enters valid username but does not click send button. |

| TC ID    | Priority | Scenario Description                                      |
|----------|----------|-----------------------------------------------------------|
| UO.VFR.01 | M        | User clicks View Friend Request button and see the friend requests. |
| UO.VFR.02 | M        | User clicks View Friend Request button and cannot see the friend requests. |
| UO.VFR.03 | M        | User clicks accept button and add it to the friend list. |
| UO.VFR.04 | M        | User clicks accept button but cannot add it to the friend list. |

| TC ID     | Priority | Scenario Description                                          |
|-----------|----------|---------------------------------------------------------------|
| UO.OFL 0.1 | M        | User clicks Friend List button and sees their friends.        |
| UO.OFL 0.2 | M        | User clicks Friend List button and cannot see their friends.  |

| TC ID     | Priority | Scenario Description                            |
|-----------|----------|-------------------------------------------------|
| UO.CL0.1  | H        | User clicks create lobby button.                |
| UO.CL0.2  | H        | Create lobby pop-up does not show up.           |
| UO.CL0.3  | H        | User enters lobby name.                         |
| UO.CL0.4  | H        | User entered non-unique lobby name.             |

| TC ID    | Priority | Scenario Description         |
|----------|----------|------------------------------|
| UO.CL0.5 | H        | User clicks join Red team.   |
| UO.CL0.6 | H        | User clicks join Blue team.  |

| TC ID    | Priority | Scenario Description               |
|----------|----------|------------------------------------|
| UO.JL0.1 | H        | User clicks Join Lobby button.     |
| UO.JL0.2 | H        | User enters valid lobby name.      |
| UO.JL0.3 | H        | User enters invalid lobby name.    |
| UO.JL0.4 | H        | User clicks join Red team.         |
| UO.JL0.5 | H        | User clicks join Blue team.        |

| TC ID       | Priority | Scenario Description                                                      |
|-------------|----------|----------------------------------------------------------------------------|
| SYSO.RTF.01 | H        | User gives permission for camera                                           |
| SYSO.RTF.02 | H        | User does not give permission for camera                                   |
| SYSO.RTF.03 | H        | User gives permission and correctly take camera frame in real time         |
| SYSO.RTF.04 | H        | User gives permission and camera frame doesn’t take frame correctly in real time |

| TC ID      | Priority | Scenario Description                                 |
|------------|----------|------------------------------------------------------|
| SYSO.SPB.01 | H        | Correctly segment opponent team body                 |
| SYSO.SPB.02 | H        | Don’t segment correctly opponent team player body    |

| TC ID      | Priority | Scenario Description                              |
|------------|----------|---------------------------------------------------|
| SYSO.HPP.01 | H        | Determine correctly hit part of opponent team player |
| SYSO.HPP.02 | H        | Don't determine correctly hit part of opponent team player |

| TC ID      | Priority | Scenario Description                                                |
|------------|----------|---------------------------------------------------------------------|
| SYSO.OMP.01 | H        | Observe the effect of output stride parameter on the speed of the model. |
| SYSO.OMP.02 | H        | Observe the effect of multiplier parameter on the speed of the model. |
| SYSO.OMP.03 | H        | Observe the effect of quantBytes parameter on the speed of the model. |
| SYSO.OMP.04 | H        | Observe the effect of segmentation threshold parameter on the speed of the model. |
| SYSO.OMP.05 | H        | Observe the effect of internal resolution parameter on the speed of the model. |

* Output stride parameter can take values 8 or 16. Multiplier parameter can take the values 0.25, 0.50, or 0.75. QuantBytes parameter can take the values 4, 2 or 1. Segmentation threshold parameter can take the values between the range 0-1. Internal resolution parameter can take the values low, medium and high. 

The tests include all the combinations of the parameters taking different values. Since there are too many parameters and possible values the parameters can take, only a summary is given in the table. 

| TC ID      | Priority | Scenario Description                                                           |
|------------|----------|--------------------------------------------------------------------------------|
| SYSO.OBP.01 | H        | Combine and reduce the body parts existing in the head. Connect to appropriate body part in the list. |
| SYSO.OMP.02 | H        | Combine and reduce the body parts existing in the arm. Connect to appropriate body part in the list. |
| SYSO.OMP.03 | H        | Combine and reduce the body parts existing in the leg. Connect to appropriate body part in the list. |
* The bodypix library includes a long list of body parts. Mainly, the body parts that are existing in the same limb are combined. 

 | TC ID      | Priority | Scenario Description                                            |
|------------|----------|-----------------------------------------------------------------|
| SYSO.LLV.01 | H        | User's location permission not granted.                         |
| SYSO.LLV.02 | H        | User's location permission granted and getting latitude and longitude values correctly. |
| SYSO.LLV.03 | H        | User's location permission granted but getting latitude and longitude values incorrectly. |

| TC ID      | Priority | Scenario Description                                            |
|------------|----------|-----------------------------------------------------------------|
| SYSO.HIC.01 | M        | User's location permission not granted.                         |
| SYSO.HIC.02 | M        | User's location permission granted and getting heading values from compass correctly. |
| SYSO.HIC.03 | M        | User's location permission granted but getting heading values from compass incorrectly. |

| TC ID      | Priority | Scenario Description                                            |
|------------|----------|-----------------------------------------------------------------|
| SYSO.CD.01 | M        | Users' location permission not granted.                         |
| SYSO.CD.02 | M        | Users' location permission granted and getting two latitude and longitude values correctly. |
| SYSO.CD.03 | M        | Users' location permission granted and getting one latitude and longitude values correctly and the other latitude and longitude values incorrectly. |
| SYSO.CD.04 | M        | Users' location permission granted and getting two latitude and longitude values incorrectly. |
| SYSO.CD.05 | M        | Users' location values are correct and calculating distance correctly. |
| SYSO.CD.06 | M        | Users' location values are correct but calculating distance incorrectly. |


## 2.8. Detailed Test Cases

### 2.1 	UO.RG.01 

| TC_ID            | UO.RG.01                                                     |
|------------------|--------------------------------------------------------------|
| **Purpose**      | Enter valid member e-mail and valid password                 |
| **Priority**     | High                                                         |
| **Estimated Time Needed** | 1-10 seconds                                          |
| **Dependency**   | Register test cases should pass.                             |
| **Setup**        | Database connection should be setup.                         |
| **Procedure**    | [A01] Go to register page. <br> [A02] Enter valid member e-mail. <br> [A03] Enter valid password. <br> [A04] Click on the “Register” button. <br> [V01] Observe that the register is successful and membership approval warning appears. |
| **Cleanup**      | Logout from app.                                             |

### 2.2. UO.RG.02

| TC_ID            | UO.RG.02                                                      |
|------------------|---------------------------------------------------------------|
| **Purpose**      | Enter valid member e-mail and invalid password                |
| **Requirements** | 2.2.1                                                         |
| **Priority**     | High                                                          |
| **Estimated Time Needed** | 1-10 seconds                                          |
| **Dependency**   | Register test cases should pass.                              |
| **Setup**        | Database connection should be setup.                          |
| **Procedure**    | [A01] Go to register page. <br> [A02] Enter valid member e-mail. <br> [A03] Enter invalid password. <br> [A04] Click on the “Register” button. <br> [V01] Observe that the register is unsuccessful and the invalid password warning appears. |
| **Cleanup**      | Page refreshes                                                |


### 2.3. UO.RG.03

| TC_ID            | UO.RG.03                                                      |
|------------------|---------------------------------------------------------------|
| **Purpose**      | Enter invalid member e-mail and valid password                |
| **Requirements** | 2.2.1                                                         |
| **Priority**     | High                                                          |
| **Estimated Time Needed** | 1-10 seconds                                          |
| **Dependency**   | Register test cases should pass.                              |
| **Setup**        | Database connection should be setup.                          |
| **Procedure**    | [A01] Go to register page. <br> [A02] Enter invalid member e-mail. <br> [A03] Enter valid password. <br> [A04] Click on the “Register” button. <br> [V01] Observe that the register is unsuccessful and the invalid e-mail warning appears. |
| **Cleanup**      | Page refreshes                                                |

### 2.4. UO.RG.04

| TC_ID            | UO.RG.04                                                      |
|------------------|---------------------------------------------------------------|
| **Purpose**      | Enter invalid member e-mail and invalid password              |
| **Requirements** | 2.2.1                                                         |
| **Priority**     | High                                                          |
| **Estimated Time Needed** | 1-10 seconds                                          |
| **Dependency**   | Register test cases should pass.                              |
| **Setup**        | Database connection should be setup.                          |
| **Procedure**    | [A01] Go to register page. <br> [A02] Enter invalid member e-mail. <br> [A03] Enter invalid password. <br> [A04] Click on the “Register” button. <br> [V01] Observe that the register is unsuccessful and the invalid e-mail and invalid password warnings appear. |
| **Cleanup**      | Page refreshes                                                |

### 2.5. UO.RG.05

| TC_ID            | UO.RG.05                                                      |
|------------------|---------------------------------------------------------------|
| **Purpose**      | Enter valid member e-mail and blank password                  |
| **Requirements** | 2.2.1                                                         |
| **Priority**     | High                                                          |
| **Estimated Time Needed** | 1-10 seconds                                          |
| **Dependency**   | Register test cases should pass.                              |
| **Setup**        | Database connection should be setup.                          |
| **Procedure**    | [A01] Go to register page. <br> [A02] Enter valid member e-mail. <br> [A03] Enter blank password. <br> [A04] Click on the “Register” button. <br> [V01] Observe that the register is unsuccessful and the password is required warning appears. |
| **Cleanup**      | Page refreshes                                                |

### 2.6. UO.RG.06

| TC_ID            | UO.RG.06                                                      |
|------------------|---------------------------------------------------------------|
| **Purpose**      | Enter blank member e-mail and valid password                  |
| **Requirements** | 2.2.1                                                         |
| **Priority**     | High                                                          |
| **Estimated Time Needed** | 1-10 seconds                                          |
| **Dependency**   | Register test cases should pass.                              |
| **Setup**        | Database connection should be setup.                          |
| **Procedure**    | [A01] Go to register page. <br> [A02] Enter blank member e-mail. <br> [A03] Enter valid password. <br> [A04] Click on the “Register” button. <br> [V01] Observe that the register is unsuccessful and the e-mail is required warning appears. |
| **Cleanup**      | Page refreshes                                                |


### 2.7. UO.RG.07

| TC_ID            | UO.RG.07                                                      |
|------------------|---------------------------------------------------------------|
| **Purpose**      | Enter valid membership admin e-mail and valid password        |
| **Requirements** | 2.2.1                                                         |
| **Priority**     | High                                                          |
| **Estimated Time Needed** | 1-10 seconds                                          |
| **Dependency**   | Register test cases should pass.                              |
| **Setup**        | Database connection should be setup.                          |
| **Procedure**    | [A01] Go to register page. <br> [A02] Enter valid membership admin e-mail. <br> [A03] Enter valid password. <br> [A04] Click on the “Register” button. <br> [V01] Observe that the register is successful and feed page appears. |
| **Cleanup**      | Logout from app.                                              |

### 2.8. UO.RG.08
| TC_ID            | UO.RG.08                                                      |
|------------------|---------------------------------------------------------------|
| **Purpose**      | Enter valid membership admin e-mail and invalid password      |
| **Requirements** | 2.2.1                                                         |
| **Priority**     | High                                                          |
| **Estimated Time Needed** | 1-10 seconds                                          |
| **Dependency**   | Register test cases should pass.                              |
| **Setup**        | Database connection should be setup.                          |
| **Procedure**    | [A01] Go to register page. <br> [A02] Enter valid membership admin e-mail. <br> [A03] Enter invalid password. <br> [A04] Click on the “Register” button. <br> [V01] Observe that the register is unsuccessful and the invalid password warning appears. |
| **Cleanup**      | Page refreshes                                                |


### 2.9. UO.LG.01

| TC_ID            | UO.LG.01                                                      |
|------------------|---------------------------------------------------------------|
| **Purpose**      | Enter valid e-mail and valid password                         |
| **Requirements** | 2.2.2                                                         |
| **Priority**     | High                                                          |
| **Estimated Time Needed** | 2 Minutes                                              |
| **Dependency**   | Register test cases should pass. A member should be created.  |
| **Setup**        | Database connection should be setup.                          |
| **Procedure**    | [A01] Go to login page. <br> [A02] Enter valid e-mail. <br> [A03] Enter valid password. <br> [A04] Click on the “Login” button. <br> [V01] Observe that the login is successful and the feed page appears. |
| **Cleanup**      | Logout                                                        |

### 2.10.UO.LG.02

| TC_ID            | UO.LG.02                                                      |
|------------------|---------------------------------------------------------------|
| **Purpose**      | Enter valid e-mail and invalid password                       |
| **Requirements** | 2.2.2                                                         |
| **Priority**     | High                                                          |
| **Estimated Time Needed** | 2 Minutes                                              |
| **Dependency**   | Register test cases should pass. A member should be created.  |
| **Setup**        | Database connection should be setup.                          |
| **Procedure**    | [A01] Go to login page. <br> [A02] Enter valid e-mail. <br> [A03] Enter invalid password. <br> [A04] Click on the “Login” button. <br> [V01] Observe that the login is unsuccessful and the invalid password warning appears. |
| **Cleanup**      | Page refreshes                                                |

### 2.11.UO.LG.03

| TC_ID            | UO.LG.03                                                      |
|------------------|---------------------------------------------------------------|
| **Purpose**      | Enter invalid e-mail and valid password                       |
| **Priority**     | High                                                          |
| **Estimated Time Needed** | 2 Minutes                                              |
| **Dependency**   | Register test cases should pass. A member should be created.  |
| **Setup**        | Database connection should be setup.                          |
| **Procedure**    | [A01] Go to login page. <br> [A02] Enter invalid e-mail. <br> [A03] Enter valid password. <br> [A04] Click on the “Login” button. <br> [V01] Observe that the login is unsuccessful and the invalid e-mail warning appears. |
| **Cleanup**      | Page refreshes                                                |

### 2.12.UO.LG.04

| TC_ID            | UO.LG.04                                                      |
|------------------|---------------------------------------------------------------|
| **Purpose**      | Enter invalid e-mail and valid password                       |
| **Priority**     | High                                                          |
| **Estimated Time Needed** | 2 Minutes                                              |
| **Dependency**   | Register test cases should pass. A member should be created.  |
| **Setup**        | Database connection should be setup.                          |
| **Procedure**    | [A01] Go to login page. <br> [A02] Enter invalid e-mail. <br> [A03] Enter valid password. <br> [A04] Click on the “Login” button. <br> [V01] Observe that the login is unsuccessful and the invalid e-mail warning appears. |
| **Cleanup**      | Page refreshes                                                |

### 2.13.UO.LG.05

| TC_ID            | UO.LG.05                                                      |
|------------------|---------------------------------------------------------------|
| **Purpose**      | Enter valid e-mail and blank password                         |
| **Priority**     | High                                                          |
| **Estimated Time Needed** | 2 Minutes                                              |
| **Dependency**   | Register test cases should pass. A member should be created.  |
| **Setup**        | Database connection should be setup.                          |
| **Procedure**    | [A01] Go to login page. <br> [A02] Enter valid e-mail. <br> [A03] Enter blank password. <br> [A04] Click on the “Login” button. <br> [V01] Observe that the login is unsuccessful and the password is required warning appears. |
| **Cleanup**      | Page refreshes                                                |

### 2.14.UO.LG.06

| TC_ID            | UO.LG.06                                                      |
|------------------|---------------------------------------------------------------|
| **Purpose**      | Enter blank e-mail and valid password                         |
| **Priority**     | High                                                          |
| **Estimated Time Needed** | 2 Minutes                                              |
| **Dependency**   | Register test cases should pass. A member should be created.  |
| **Setup**        | Database connection should be setup.                          |
| **Procedure**    | [A01] Go to login page. <br> [A02] Enter blank e-mail. <br> [A03] Enter valid password. <br> [A04] Click on the “Login” button. <br> [V01] Observe that the login is unsuccessful and the email is required warning appears. |
### 2.15.UO.DTH.01

| TC_ID                    | UO.DTH.01                                                |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User sees the Home Page after successful login.          |
| **Priority**             | Medium                                                   |
| **Estimated Time Needed**| 2-10 seconds                                             |
| **Dependency**           | User should be logged in                                  |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User logs into the system. <br> [A02] System directs user to the Home page. <br> [A03] User sees his/her name on the Home page. <br> [V01] Observe that user can use the buttons on the screen. |
| **Cleanup**              | Logout                                                   |

### 2.16.UO.DTH.02

| TC_ID                    | UO.DTH.02                                                |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User cannot see the Home Page after successful login.    |
| **Priority**             | Medium                                                   |
| **Estimated Time Needed**| 2-10 seconds                                             |
| **Dependency**           | User should be logged in                                  |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User logs into the system. <br> [A02] System does not direct the user to the Home Page. <br> [A03] User sees a blank page. <br> [V01] Observe that user cannot use the buttons on the screen. |
| **Cleanup**              | Logout                                                   |

### 2.17.UO.SFR.01

| TC_ID                    | UO.SFR.01                                                |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User enters valid username and clicks send button.       |
| **Priority**             | Medium                                                   |
| **Estimated Time Needed**| 2-10 seconds                                             |
| **Dependency**           | User should be logged in                                  |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User clicks send friend request button. <br> [A02] System opens pop up screen. <br> [A03] User enters valid username for sending friendship request. <br> [A04] User clicks Send button. <br> [V01] Observe that pop up screen closed after request is sent. |
| **Cleanup**              | Return to the Home Page                                  |

### 2.18.UO.SFR.02

| TC_ID                    | UO.SFR.02                                                |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User enters invalid username and clicks send button.     |
| **Priority**             | Medium                                                   |
| **Estimated Time Needed**| 2-10 seconds                                             |
| **Dependency**           | User should be logged in                                  |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User clicks send friend request button. <br> [A02] System opens pop up screen. <br> [A03] User enters invalid username for sending friendship request. <br> [A04] User clicks Send button. <br> [A05] System displays warning message. <br> [V01] Observe that system displays warning message. |
| **Cleanup**              | Return to the Home Page                                  |

### 2.19.UO.SFR.03

| TC_ID                    | UO.SFR.03                                                |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User enters blank username and clicks send button.       |
| **Priority**             | Medium                                                   |
| **Estimated Time Needed**| 2-10 seconds                                             |
| **Dependency**           | User should be logged in                                  |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User clicks send friend request button. <br> [A02] System opens pop up screen. <br> [A03] User enters blank username for sending friendship request. <br> [A04] User clicks Send button. <br> [A05] System displays warning message. <br> [V01] Observe that system displays warning message. |
| **Cleanup**              | Return to the Home Page                                  |

### 2.20.UO.VFR.01

| TC_ID                    | UO.VFR.01                                                |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User clicks View Friend Request button and sees the friend requests. |
| **Priority**             | Medium                                                   |
| **Estimated Time Needed**| 2-10 seconds                                             |
| **Dependency**           | User should be logged in                                  |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User clicks view friend request button. <br> [A02] System opens pop up screen. <br> [A03] User sees the friend requests. <br> [V01] Observe that system opens pop up screen. |
| **Cleanup**              | Return to the Home Page                                  |

### 2.21.UO.VFR.02

| TC_ID                    | UO.VFR.02                                                |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User clicks View Friend Request button and cannot see the friend requests. |
| **Priority**             | Medium                                                   |
| **Estimated Time Needed**| 2-10 seconds                                             |
| **Dependency**           | User should be logged in                                  |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User clicks view friend request button. <br> [A02] System opens pop up screen. <br> [A03] User cannot see the friend requests. <br> [V01] Observe that system opens pop up screen but it is empty. |
| **Cleanup**              | Return to the Home Page                                  |

### 2.22.UO.VFR.03

| TC_ID                    | UO.VFR.03                                                |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User clicks accept button and adds it to the friend list.|
| **Priority**             | Medium                                                   |
| **Estimated Time Needed**| 2-10 seconds                                             |
| **Dependency**           | User should be logged in                                  |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User clicks view friend request button. <br> [A02] System opens pop up screen. <br> [A03] User sees the friend requests. <br> [A04] User clicks accept button. <br> [A05] System displays successful message. <br> [A06] System closes pop up screen. <br> [V01] Observe that system displays successful message. |
| **Cleanup**              | Return to the Home Page                                  |

### 2.23.UO.VFR.04

| TC_ID                    | UO.VFR.04                                                |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User clicks accept button but cannot add it to the friend list. |
| **Priority**             | Medium                                                   |
| **Estimated Time Needed**| 2-10 seconds                                             |
| **Dependency**           | User should be logged in                                  |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User clicks view friend request button. <br> [A02] System opens pop up screen. <br> [A03] User sees the friend requests. <br> [A04] User clicks accept button. <br> [A05] System displays warning message. <br> [A06] System closes pop up screen. <br> [V01] Observe that system displays warning message. |
| **Cleanup**              | Return to the Home Page                                  |

### 2.24.UO.OFL.01

| TC_ID                    | UO.OFL.01                                                |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User clicks Friend List button and sees their friends.   |
| **Priority**             | Medium                                                   |
| **Estimated Time Needed**| 2-10 seconds                                             |
| **Dependency**           | User should be logged in                                  |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User clicks friend list button. <br> [A02] System opens pop up screen. <br> [A03] User sees his/her friends. <br> [V01] Observe that system opens pop up screen. |
| **Cleanup**              | Return to the Home Page                                  |

### 2.25.UO.OFL.02

| TC_ID                    | UO.OFL.02                                                |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User clicks Friend List button and cannot see their friends. |
| **Priority**             | Medium                                                   |
| **Estimated Time Needed**| 2-10 seconds                                             |
| **Dependency**           | User should be logged in                                  |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User clicks friend list button. <br> [A02] System opens pop up screen. <br> [A03] User cannot see his/her friends. <br> [V01] Observe that system displays friend list is empty. |
| **Cleanup**              | Return to the Home Page                                 

 |

### 2.26.UO.CL.01

| TC_ID                    | UO.CL.01                                                 |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User sees the create lobby pop-up.                       |
| **Priority**             | High                                                     |
| **Estimated Time Needed**| 0-3 seconds                                              |
| **Dependency**           | User should be logged in. <br> User should not be in a current lobby. |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User logs into the system. <br> [A02] System directs to the home page. <br> [A03] User sees “Create Lobby” button. <br> [V01] Observe that the create lobby pop-up is shown. |
| **Cleanup**              | Return back to main page                                 |

### 2.27.UO.CL.02

| TC_ID                    | UO.CL.02                                                 |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | “Create lobby” pop-up does not show up                   |
| **Priority**             | High                                                     |
| **Estimated Time Needed**| 0-3 seconds                                              |
| **Dependency**           | User should be logged in. <br> User should not be in a current lobby. |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User logs into the system. <br> [A02] System directs to the home page. <br> [A03] User sees create lobby button. <br> [V01] Observe that the create lobby pop-up does not show up. |
| **Cleanup**              | Return back to main page                                 |

### 2.28.UO.CL.03

| TC_ID                    | UO.CL.03                                                 |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User enters a string to identify new lobby name.         |
| **Priority**             | High                                                     |
| **Estimated Time Needed**| 0-3 seconds                                              |
| **Dependency**           | User should be logged in. <br> User should not be in a current lobby. |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User logs into the system. <br> [A02] System directs to the home page. <br> [A03] User sees create lobby button. <br> [A04] Click on the “Create lobby” button. <br> [V01] Observe that the pop-up shows up and input field is ready. |
| **Cleanup**              | Return back to main page                                 |

### 2.29.UO.CL.04

| TC_ID                    | UO.CL.04                                                 |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User enters a non-unique string to identify new lobby name. |
| **Priority**             | High                                                     |
| **Estimated Time Needed**| 0-3 seconds                                              |
| **Dependency**           | User should be logged in. <br> User should not be in a current lobby. <br> A member should be created. |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User logs into the system. <br> [A02] System directs to the home page. <br> [A03] User sees create lobby button. <br> [A04] Click on the “Create lobby” button. <br> [A05] User enters a non-unique lobby name. <br> [V01] Observe that the error pop-up shows up. |
| **Cleanup**              | Return back to main page                                 |

### 2.30.UO.CL.05

| TC_ID                    | UO.CL.05                                                 |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User enters a lobby name and clicks “Join Red Team”      |
| **Priority**             | High                                                     |
| **Estimated Time Needed**| 0-2 seconds                                              |
| **Dependency**           | User should be logged in. <br> User should not be in a current lobby. |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User logs into the system. <br> [A02] System directs to the home page. <br> [A03] User sees create lobby button. <br> [A04] Click on the “Create lobby” button. <br> [A05] User enters a lobby name. <br> [A06] User clicks “Join Red Team” button. <br> [V01] Observe that lobby is created. <br> [V02] Observe that user joined red team. |
| **Cleanup**              | Return back to main page                                 |

### 2.31.UO.CL.06

| TC_ID                    | UO.CL.06                                                 |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User enters a lobby name and clicks “Join Blue Team”     |
| **Priority**             | High                                                     |
| **Estimated Time Needed**| 0-2 seconds                                              |
| **Dependency**           | User should be logged in. <br> User should not be in a current lobby. |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User logs into the system. <br> [A02] System directs to the home page. <br> [A03] User sees create lobby button. <br> [A04] Click on the “Create lobby” button. <br> [A05] User enters a lobby name. <br> [A06] User clicks “Join Blue Team” button. <br> [V01] Observe that lobby is created. <br> [V02] Observe that user joined blue team. |
| **Cleanup**              | Return back to main page                                 |
<html>
<body>
<!--StartFragment--><div class="flex flex-grow flex-col max-w-full" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; display: flex; max-width: 100%; flex-grow: 1; flex-direction: column; color: rgb(13, 13, 13); font-family: ui-sans-serif, -apple-system, system-ui, &quot;Segoe UI&quot;, Roboto, Ubuntu, Cantarell, &quot;Noto Sans&quot;, sans-serif, Helvetica, &quot;Apple Color Emoji&quot;, Arial, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div data-message-author-role="assistant" data-message-id="77918442-d13d-41d3-830b-39ec535fc154" dir="auto" class="min-h-[20px] text-message flex flex-col items-start whitespace-pre-wrap break-words [.text-message+&amp;]:mt-5 juice:w-full juice:items-end overflow-x-auto gap-2" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; display: flex; min-height: 20px; flex-direction: column; align-items: flex-end; gap: 0.5rem; overflow-x: auto; white-space: pre-wrap; overflow-wrap: break-word; width: 712px;"><div class="flex w-full flex-col gap-1 juice:empty:hidden juice:first:pt-[3px]" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; display: flex; width: 712px; flex-direction: column; gap: 0.25rem; padding-top: 3px;"><div class="markdown prose w-full break-words dark:prose-invert light" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; color: var(--tw-prose-body); max-width: none; --tw-prose-body: var(--text-primary); --tw-prose-headings: var(--text-primary); --tw-prose-lead: var(--text-primary); --tw-prose-links: var(--text-primary); --tw-prose-bold: var(--text-primary); --tw-prose-counters: var(--text-primary); --tw-prose-bullets: var(--text-primary); --tw-prose-hr: var(--border-xheavy); --tw-prose-quotes: var(--text-primary); --tw-prose-quote-borders: #e5e7eb; --tw-prose-captions: var(--text-secondary); --tw-prose-code: var(--text-primary); --tw-prose-pre-code: #e5e7eb; --tw-prose-pre-bg: #1f2937; --tw-prose-th-borders: #d1d5db; --tw-prose-td-borders: #e5e7eb; --tw-prose-invert-body: var(--text-primary); --tw-prose-invert-headings: var(--text-primary); --tw-prose-invert-lead: var(--text-primary); --tw-prose-invert-links: var(--text-primary); --tw-prose-invert-bold: var(--text-primary); --tw-prose-invert-counters: var(--text-primary); --tw-prose-invert-bullets: var(--text-primary); --tw-prose-invert-hr: var(--border-xheavy); --tw-prose-invert-quotes: var(--text-primary); --tw-prose-invert-quote-borders: #374151; --tw-prose-invert-captions: var(--text-secondary); --tw-prose-invert-code: var(--text-primary); --tw-prose-invert-pre-code: #d1d5db; --tw-prose-invert-pre-bg: rgba(0,0,0,.5); --tw-prose-invert-th-borders: #4b5563; --tw-prose-invert-td-borders: #374151; font-size: 1rem; line-height: 1.75; width: 712px; overflow-wrap: break-word;"><h3 style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; font-size: 1.25em; font-weight: 600; margin: 0px 0px 0.5rem; line-height: 1.6; color: var(--tw-prose-headings);">2.32.UO.JL.01</h3>
TC_ID | UO.JL.01
-- | --
Purpose | User clicks “Join Lobby” button.
Priority | High
Estimated Time Needed | 0-1 seconds
Dependency | User should be logged in. <br> User should not be in a current lobby. <br> Lobby must be created.
Setup | Database connection should be setup.
Procedure | [A01] User logs into the system. <br> [A02] System directs to the home page. <br> [A03] User sees “Join Lobby” button. <br> [A04] Click on the “Join Lobby” button. <br> [V01] Observe that join lobby pop-up shows up.
Cleanup | Return back to main page

</div></div></div></div><div class="mt-1 flex gap-3 empty:hidden juice:-ml-3" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; margin-top: 0.25rem; display: flex; gap: 0.75rem; color: rgb(13, 13, 13); font-family: ui-sans-serif, -apple-system, system-ui, &quot;Segoe UI&quot;, Roboto, Ubuntu, Cantarell, &quot;Noto Sans&quot;, sans-serif, Helvetica, &quot;Apple Color Emoji&quot;, Arial, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="items-center justify-start rounded-xl p-1 flex" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; display: flex; align-items: center; justify-content: flex-start; border-radius: 0.75rem; padding: 0.25rem;"><div class="flex items-center" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; display: flex; align-items: center;"><span class="" data-state="closed" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ;"><button class="rounded-lg text-token-text-secondary hover:bg-token-main-surface-secondary" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; font-feature-settings: inherit; color: var(--text-secondary); font-family: inherit; font-size: 16px; font-variation-settings: inherit; font-weight: inherit; letter-spacing: inherit; line-height: inherit; margin: 0px; padding: 0px; text-transform: none; appearance: button; background-color: transparent; background-image: none; cursor: pointer; border-radius: 0.5rem;"><span class="flex h-[30px] w-[30px] items-center justify-center" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; display: flex; height: 30px; width: 30px; align-items: center; justify-content: center;"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M11 4.9099C11 4.47485 10.4828 4.24734 10.1621 4.54132L6.67572 7.7372C6.49129 7.90626 6.25019 8.00005 6 8.00005H4C3.44772 8.00005 3 8.44776 3 9.00005V15C3 15.5523 3.44772 16 4 16H6C6.25019 16 6.49129 16.0938 6.67572 16.2629L10.1621 19.4588C10.4828 19.7527 11 19.5252 11 19.0902V4.9099ZM8.81069 3.06701C10.4142 1.59714 13 2.73463 13 4.9099V19.0902C13 21.2655 10.4142 22.403 8.81069 20.9331L5.61102 18H4C2.34315 18 1 16.6569 1 15V9.00005C1 7.34319 2.34315 6.00005 4 6.00005H5.61102L8.81069 3.06701ZM20.3166 6.35665C20.8019 6.09313 21.409 6.27296 21.6725 6.75833C22.5191 8.3176 22.9996 10.1042 22.9996 12.0001C22.9996 13.8507 22.5418 15.5974 21.7323 17.1302C21.4744 17.6185 20.8695 17.8054 20.3811 17.5475C19.8927 17.2896 19.7059 16.6846 19.9638 16.1962C20.6249 14.9444 20.9996 13.5175 20.9996 12.0001C20.9996 10.4458 20.6064 8.98627 19.9149 7.71262C19.6514 7.22726 19.8312 6.62017 20.3166 6.35665ZM15.7994 7.90049C16.241 7.5688 16.8679 7.65789 17.1995 8.09947C18.0156 9.18593 18.4996 10.5379 18.4996 12.0001C18.4996 13.3127 18.1094 14.5372 17.4385 15.5604C17.1357 16.0222 16.5158 16.1511 16.0539 15.8483C15.5921 15.5455 15.4632 14.9255 15.766 14.4637C16.2298 13.7564 16.4996 12.9113 16.4996 12.0001C16.4996 10.9859 16.1653 10.0526 15.6004 9.30063C15.2687 8.85905 15.3578 8.23218 15.7994 7.90049Z" fill="currentColor"></path></svg></span></button></span><span class="" data-state="closed" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ;"><button class="rounded-lg text-token-text-secondary hover:bg-token-main-surface-secondary" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; font-feature-settings: inherit; color: var(--text-secondary); font-family: inherit; font-size: 16px; font-variation-settings: inherit; font-weight: inherit; letter-spacing: inherit; line-height: inherit; margin: 0px; padding: 0px; text-transform: none; appearance: button; background-color: transparent; background-image: none; cursor: pointer; border-radius: 0.5rem;"><span class="flex h-[30px] w-[30px] items-center justify-center" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; display: flex; height: 30px; width: 30px; align-items: center; justify-content: center;"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" class="icon-md-heavy"><path fill="currentColor" fill-rule="evenodd" d="M7 5a3 3 0 0 1 3-3h9a3 3 0 0 1 3 3v9a3 3 0 0 1-3 3h-2v2a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3v-9a3 3 0 0 1 3-3h2zm2 2h5a3 3 0 0 1 3 3v5h2a1 1 0 0 0 1-1V5a1 1 0 0 0-1-1h-9a1 1 0 0 0-1 1zM5 9a1 1 0 0 0-1 1v9a1 1 0 0 0 1 1h9a1 1 0 0 0 1-1v-9a1 1 0 0 0-1-1z" clip-rule="evenodd"></path></svg></span></button></span><span class="" data-state="closed" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ;"><button class="rounded-lg text-token-text-secondary hover:bg-token-main-surface-secondary" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; font-feature-settings: inherit; color: var(--text-secondary); font-family: inherit; font-size: 16px; font-variation-settings: inherit; font-weight: inherit; letter-spacing: inherit; line-height: inherit; margin: 0px; padding: 0px; text-transform: none; appearance: button; background-color: transparent; background-image: none; cursor: pointer; border-radius: 0.5rem;"><span class="flex h-[30px] w-[30px] items-center justify-center" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; display: flex; height: 30px; width: 30px; align-items: center; justify-content: center;"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" class="icon-md-heavy"><path fill="currentColor" d="M3.07 10.876C3.623 6.436 7.41 3 12 3a9.15 9.15 0 0 1 6.012 2.254V4a1 1 0 1 1 2 0v4a1 1 0 0 1-1 1H15a1 1 0 1 1 0-2h1.957A7.15 7.15 0 0 0 12 5a7 7 0 0 0-6.946 6.124 1 1 0 1 1-1.984-.248m16.992 1.132a1 1 0 0 1 .868 1.116C20.377 17.564 16.59 21 12 21a9.15 9.15 0 0 1-6-2.244V20a1 1 0 1 1-2 0v-4a1 1 0 0 1 1-1h4a1 1 0 1 1 0 2H7.043A7.15 7.15 0 0 0 12 19a7 7 0 0 0 6.946-6.124 1 1 0 0 1 1.116-.868"></path></svg></span></button></span><div class="flex" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; display: flex;"><span class="" data-state="closed" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ;"><button class="rounded-lg text-token-text-secondary hover:bg-token-main-surface-secondary" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; font-feature-settings: inherit; color: var(--text-secondary); font-family: inherit; font-size: 16px; font-variation-settings: inherit; font-weight: inherit; letter-spacing: inherit; line-height: inherit; margin: 0px; padding: 0px; text-transform: none; appearance: button; background-color: transparent; background-image: none; cursor: pointer; border-radius: 0.5rem;"><span class="flex h-[30px] w-[30px] items-center justify-center" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; display: flex; height: 30px; width: 30px; align-items: center; justify-content: center;"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M11.8727 21.4961C11.6725 21.8466 11.2811 22.0423 10.8805 21.9922L10.4267 21.9355C7.95958 21.6271 6.36855 19.1665 7.09975 16.7901L7.65054 15H6.93226C4.29476 15 2.37923 12.4921 3.0732 9.94753L4.43684 4.94753C4.91145 3.20728 6.49209 2 8.29589 2H18.0045C19.6614 2 21.0045 3.34315 21.0045 5V12C21.0045 13.6569 19.6614 15 18.0045 15H16.0045C15.745 15 15.5054 15.1391 15.3766 15.3644L11.8727 21.4961ZM14.0045 4H8.29589C7.39399 4 6.60367 4.60364 6.36637 5.47376L5.00273 10.4738C4.65574 11.746 5.61351 13 6.93226 13H9.00451C9.32185 13 9.62036 13.1506 9.8089 13.4059C9.99743 13.6612 10.0536 13.9908 9.96028 14.2941L9.01131 17.3782C8.6661 18.5002 9.35608 19.6596 10.4726 19.9153L13.6401 14.3721C13.9523 13.8258 14.4376 13.4141 15.0045 13.1902V5C15.0045 4.44772 14.5568 4 14.0045 4ZM17.0045 13V5C17.0045 4.64937 16.9444 4.31278 16.8338 4H18.0045C18.5568 4 19.0045 4.44772 19.0045 5V12C19.0045 12.5523 18.5568 13 18.0045 13H17.0045Z" fill="currentColor"></path></svg></span></button></span></div><span class="" data-state="closed" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ;"><button type="button" id="radix-:r91:" aria-haspopup="menu" aria-expanded="false" data-state="closed" class="cursor-pointer rounded-md px-1 text-token-text-secondary h-[30px] hover:bg-token-main-surface-secondary" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; font-feature-settings: inherit; color: var(--text-secondary); font-family: inherit; font-size: 16px; font-variation-settings: inherit; font-weight: inherit; letter-spacing: inherit; line-height: inherit; margin: 0px; padding: 0px 0.25rem; text-transform: none; appearance: button; background-color: transparent; background-image: none; cursor: pointer; height: 30px; border-radius: 0.375rem;"><div class="flex items-center pb-0.5 juice:pb-0" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; display: flex; align-items: center; padding-bottom: 0px;"><div class="[&amp;_svg]:h-full [&amp;_svg]:w-full icon-md h-4 w-4" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; stroke-width: 1.5; flex-shrink: 0; height: 1rem; width: 1rem;"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24"><path fill="currentColor" d="M19.898.855a.4.4 0 0 0-.795 0c-.123 1.064-.44 1.802-.943 2.305-.503.503-1.241.82-2.306.943a.4.4 0 0 0 .001.794c1.047.119 1.801.436 2.317.942.512.504.836 1.241.93 2.296a.4.4 0 0 0 .796 0c.09-1.038.413-1.792.93-2.308.515-.516 1.269-.839 2.306-.928a.4.4 0 0 0 .001-.797c-1.055-.094-1.792-.418-2.296-.93-.506-.516-.823-1.27-.941-2.317Z"></path><path fill="currentColor" d="M12.001 1.5a1 1 0 0 1 .993.887c.313 2.77 1.153 4.775 2.5 6.146 1.34 1.366 3.3 2.223 6.095 2.47a1 1 0 0 1-.003 1.993c-2.747.238-4.75 1.094-6.123 2.467-1.373 1.374-2.229 3.376-2.467 6.123a1 1 0 0 1-1.992.003c-.248-2.795-1.105-4.754-2.47-6.095-1.372-1.347-3.376-2.187-6.147-2.5a1 1 0 0 1-.002-1.987c2.818-.325 4.779-1.165 6.118-2.504 1.339-1.34 2.179-3.3 2.504-6.118A1 1 0 0 1 12 1.5ZM6.725 11.998c1.234.503 2.309 1.184 3.21 2.069.877.861 1.56 1.888 2.063 3.076.5-1.187 1.18-2.223 2.051-3.094.871-.87 1.907-1.55 3.094-2.05-1.188-.503-2.215-1.187-3.076-2.064-.885-.901-1.566-1.976-2.069-3.21-.505 1.235-1.19 2.3-2.081 3.192-.891.89-1.957 1.576-3.192 2.082Z"></path></svg></div><span class="line-clamp-1 text-sm" style="border: 0px solid rgb(227, 227, 227); box-sizing: border-box; --tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(69,89,164,.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; --tw-shadow-colored: 0 0 transparent; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; -webkit-line-clamp: 1; -webkit-box-orient: vertical; display: -webkit-box; overflow: hidden; font-size: 0.875rem; line-height: 1.25rem; opacity: 0; padding-left: 0px; width: 0px;"></span></div></button></span></div></div></div><!--EndFragment-->
</body>
</html>
