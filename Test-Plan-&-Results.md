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


## 2.Detailed Test Cases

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

### 2.32.UO.JL.01

| TC_ID                    | UO.JL.01                                                |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User clicks “Join Lobby” button.                         |
| **Priority**             | High                                                     |
| **Estimated Time Needed**| 0-1 seconds                                              |
| **Dependency**           | User should be logged in. <br> User should not be in a current lobby. <br> Lobby must be created. |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User logs into the system. <br> [A02] System directs to the home page. <br> [A03] User sees “Join Lobby” button. <br> [A04] Click on the “Join Lobby” button. <br> [V01] Observe that join lobby pop-up shows up. |
| **Cleanup**              | Return back to main page                                 |

### 2.33.UO.JL.02

| TC_ID                    | UO.JL.02                                                |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User enters valid lobby name on join lobby pop-up.       |
| **Priority**             | High                                                     |
| **Estimated Time Needed**| 0-1 seconds                                              |
| **Dependency**           | User should be logged in. <br> User should not be in a current lobby. <br> Lobby must be created. |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User logs into the system. <br> [A02] System directs to the home page. <br> [A03] User sees “Join Lobby” button. <br> [A04] Click on the “Join Lobby” button. <br> [A05] User enters a valid lobby name. <br> [V01] Observe that user can choose between Team Red and Team Blue. |
| **Cleanup**              | Return back to main page                                 |

### 2.34.UO.JL.03

| TC_ID                    | UO.JL.03                                                |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User enters invalid lobby name on join lobby pop-up.     |
| **Priority**             | High                                                     |
| **Estimated Time Needed**| 0-1 seconds                                              |
| **Dependency**           | User should be logged in. <br> User should not be in a current lobby. <br> Lobby must be created. |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User logs into the system. <br> [A02] System directs to the home page. <br> [A03] User sees “Join Lobby” button. <br> [A04] Click on the “Join Lobby” button. <br> [A05] User enters an invalid lobby name. <br> [V01] Observe that user cannot choose to join any team after selection. |
| **Cleanup**              | Return back to main page                                 |

### 2.35.UO.JL.04

| TC_ID                    | UO.JL.04                                                |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User enters a lobby name and clicks join Red Team.       |
| **Priority**             | High                                                     |
| **Estimated Time Needed**| 0-1 seconds                                              |
| **Dependency**           | User should be logged in. <br> User should not be in a current lobby. <br> Lobby must be created. |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User logs into the system. <br> [A02] System directs to the home page. <br> [A03] User sees “Join Lobby” button. <br> [A04] Click on the “Join Lobby” button. <br> [A05] User enters a valid lobby name. <br> [A06] User clicks a “Join Red Team” button. <br> [V01] Observe that user joins the lobby created and is on the red team. |
| **Cleanup**              | Return back to main page                                 |

### 2.36.UO.JL.05

| TC_ID                    | UO.JL.05                                                |
|--------------------------|----------------------------------------------------------|
| **Purpose**              | User enters a lobby name and clicks join Blue Team.      |
| **Priority**             | High                                                     |
| **Estimated Time Needed**| 0-1 seconds                                              |
| **Dependency**           | User should be logged in. <br> User should not be in a current lobby. <br> Lobby must be created. |
| **Setup**                | Database connection should be setup.                     |
| **Procedure**            | [A01] User logs into the system. <br> [A02] System directs to the home page. <br> [A03] User sees “Join Lobby” button. <br> [A04] Click on the “Join Lobby” button. <br> [A05] User enters a valid lobby name. <br> [A06] User clicks a “Join Blue Team” button. <br> [V01] Observe that user joins the lobby created and is on the blue team. |
| **Cleanup**              | Return back to main page                                 |

### 2.37.SYSO.RTF.01

| TC_ID           | SYSO.RTF.01                      |
|-----------------|----------------------------------|
| **Purpose**     | Use the camera for game.         |
| **Requirements**|                                  |
| **Priority**    | High                             |
| **Estimated Time Needed** | 10 Seconds              |
| **Dependency**  | Login test case should pass.     |
| **Setup**       | Database connection should be setup. |
| **Procedure**   | [A01] Go to login page. <br> [A02] Enter valid information for login. <br> [A03] Enter the app with account. <br> [A04] Give permission to app for using camera. <br> [V01] Observe that the camera permission enabled and app open. |
| **Cleanup**     | Link to main page.               |

### 2.38.SYSO.RTF.02

| TC_ID           | SYSO.RTF.02                      |
|-----------------|----------------------------------|
| **Purpose**     | Use the camera for game.         |
| **Requirements**|                                  |
| **Priority**    | High                             |
| **Estimated Time Needed** | 10 Seconds              |
| **Dependency**  | Login test case should pass.     |
| **Setup**       | Database connection should be setup. |
| **Procedure**   | [A01] Go to login page. <br> [A02] Enter valid information for login. <br> [A03] Enter the app with account. <br> [A04] Don't give permission to app for using camera. <br> [V01] Observe that the app doesn’t open. |
| **Cleanup**     | Logout from app.                 |

### 2.39.SYSO.RTF.03

| TC_ID           | SYSO.RTF.03                      |
|-----------------|----------------------------------|
| **Purpose**     | Use the camera for game.         |
| **Requirements**|                                  |
| **Priority**    | High                             |
| **Estimated Time Needed** | 5 Seconds              |
| **Dependency**  | Start game test case should pass.|
| **Setup**       | Game should be started.          |
| **Procedure**   | [A01] Enter to app. <br> [A02] Enter to game. <br> [A03] Click shoot button in the game. <br> [V01] Observe that the app takes camera frame with low latency for segmentation. |
| **Cleanup**     | Frame will be used for segmentation. |

### 2.40.SYSO.RTF.04

| TC_ID           | SYSO.RTF.04                      |
|-----------------|----------------------------------|
| **Purpose**     | Use the camera for game.         |
| **Requirements**|                                  |
| **Priority**    | High                             |
| **Estimated Time Needed** | 5 Seconds               |
| **Dependency**  | Start game test case should pass.|
| **Setup**       | Game should be started.          |
| **Procedure**   | [A01] Enter to app. <br> [A02] Enter to game. <br> [A03] Click shoot button in the game. <br> [V01] Observe that the app doesn’t take camera frame. |
| **Cleanup**     | Frame can’t be used for segmentation. |

### 2.41.SYSO.SPB.01

| TC_ID           | SYSO.SPB.01                      |
|-----------------|----------------------------------|
| **Purpose**     | Segmenting Player Body for Using in the Game |
| **Requirements**|                                  |
| **Priority**    | High                             |
| **Estimated Time Needed** | 1-10 Seconds            |
| **Dependency**  | Shooting button click test case should pass.|
| **Setup**       | Database connection should be setup. |
| **Procedure**   | [A01] Enter to app. <br> [A02] Enter to game. <br> [A03] Click shoot button in the game. <br> [V01] Observe that the app takes camera frame and segment player body. |
| **Cleanup**     | Player can be hit opponent players. |

### 2.42.SYSO.SPB.02

| TC_ID           | SYSO.SPB.02                      |
|-----------------|----------------------------------|
| **Purpose**     | Segmenting Player Body for Using in the Game |
| **Requirements**|                                  |
| **Priority**    | High                             |
| **Estimated Time Needed** | 1-10 Seconds            |
| **Dependency**  | Shooting button click test case should pass.|
| **Setup**       | Database connection should be setup. |
| **Procedure**   | [A01] Enter to app. <br> [A02] Enter to game. <br> [A03] Click shoot button in the game. <br> [V01] Observe that the app takes camera frame but doesn’t segment player body correctly. |
| **Cleanup**     | Player can’t hit opponent players. |

### 2.43.SYSO.HPP.01

| TC_ID           | SYSO.HPP.01                      |
|-----------------|----------------------------------|
| **Purpose**     | Determine correctly hit part of opponent player |
| **Requirements**|                                  |
| **Priority**    | High                             |
| **Estimated Time Needed** | 1-10 Seconds            |
| **Dependency**  | Segment player body test case should pass.|
| **Setup**       | Database connection should be setup. |
| **Procedure**   | [A01] Enter to app. <br> [A02] Enter to game. <br> [A03] Click shoot button in the game. <br> [A03] Segment body from the AI model. <br> [V01] Observe that the app determines hit part of person and deals the right damage. |
| **Cleanup**     | Correct damage apply to the hit person. |

### 2.44.SYSO.HPP.02

| TC_ID           | SYSO.HPP.02                      |
|-----------------|----------------------------------|
| **Purpose**     | Determine correctly hit part of opponent player |
| **Requirements**|                                  |
| **Priority**    | High                             |
| **Estimated Time Needed** | 1-10 Seconds            |
| **Dependency**  | Segment player body test case should pass.|
| **Setup**       | Database connection should be setup. |
| **Procedure**   | [A01] Enter to app. <br> [A02] Enter to game. <br> [A03] Click shoot button in the game. <br> [A03] Segment body from the AI model. <br> [V01] Observe that the app doesn’t correctly determine hit part of person and doesn’t deal the right damage. |
| **Cleanup**     | Incorrect damage apply to the hit person. |

### 2.45.SYSO.OMP.01

| TC_ID           | SYSO.OMP.01                      |
|-----------------|----------------------------------|
| **Purpose**     | Observe the effect of output stride parameter to the speed of the model. |
| **Priority**    | High                             |
| **Estimated Time Needed** | 3-10 Seconds            |
| **Dependency**  | Output stride parameter test cases should pass.|
| **Setup**       | Bodypix model should be loaded.  |
| **Procedure**   | [A01] Enter to app. <br> [A02] Start the game. <br> [A03] Click shoot button. <br> [V01] Observe that the model is accelerated when the value of output stride is increased. |
| **Cleanup**     | -                                |

### 2.46.SYSO.OMP.02

| TC_ID           | SYSO.OMP.02                      |
|-----------------|----------------------------------|
| **Purpose**     | Observe the effect of multiplier parameter to the speed of the model. |
| **Priority**    | High                             |
| **Estimated Time Needed** | 3-10 Seconds            |
| **Dependency**  | Output stride parameter test cases should pass.|
| **Setup**       | Bodypix model should be loaded.  |
| **Procedure**   | [A01] Enter to app. <br> [A02] Start the game. <br> [A03] Click shoot button. <br> [V01] Observe that the model is accelerated when the value of multiplier is decreased. The ideal value is 0.5. |
| **Cleanup**     | -                                |

### 2.47.SYSO.OMP.03

| TC_ID           | SYSO.OMP.03                      |
|-----------------|----------------------------------|
| **Purpose**     | Observe the effect of quantBytes parameter to the speed of the model. |
| **Priority**    | High                             |
| **Estimated Time Needed** | 3-10 Seconds            |
| **Dependency**  | Output stride parameter test cases should pass.|
| **Setup**       | Bodypix model should be loaded.  |
| **Procedure**   | [A01] Enter to app. <br> [A02] Start the game. <br> [A03] Click shoot button. <br> [V01] Observe that the model is accelerated when the value of quantBytes is decreased. |
| **Cleanup**     | -                                |


### 2.48.SYSO.OMP.04

| TC_ID           | SYSO.OMP.04                      |
|-----------------|----------------------------------|
| **Purpose**     | Observe the effect of segmentation threshold parameter to the speed of the model. |
| **Priority**    | High                             |
| **Estimated Time Needed** | 3-10 Seconds            |
| **Dependency**  | Output stride parameter test cases should pass.|
| **Setup**       | Bodypix model should be loaded.  |
| **Procedure**   | [A01] Enter to app. <br> [A02] Start the game. <br> [A03] Click shoot button. <br> [V01] Observe that the model is accelerated when the value of segmentation threshold is decreased. |
| **Cleanup**     | -                                |

### 2.49.SYSO.OMP.05

| TC_ID           | SYSO.OMP.05                      |
|-----------------|----------------------------------|
| **Purpose**     | Observe the effect of internal resolution parameter to the speed of the model. |
| **Priority**    | High                             |
| **Estimated Time Needed** | 3-10 Seconds            |
| **Dependency**  | Output stride parameter test cases should pass.|
| **Setup**       | Bodypix model should be loaded.  |
| **Procedure**   | [A01] Enter to app. <br> [A02] Start the game. <br> [A03] Click shoot button. <br> [V01] Observe that the model is accelerated when the value of internal resolution is decreased. |
| **Cleanup**     | -                                |

### 2.50.SYSO.OBP.01

| TC_ID           | SYSO.OBP.01                      |
|-----------------|----------------------------------|
| **Purpose**     | Observe the effect of combining and reducing the body parts existing in the head to the speed of the model. |
| **Priority**    | High                             |
| **Estimated Time Needed** | 3-10 Seconds            |
| **Dependency**  | Output stride parameter test cases should pass.|
| **Setup**       | Bodypix model should be loaded.  |
| **Procedure**   | [A01] Enter to app. <br> [A02] Start the game. <br> [A03] Click shoot button. <br> [V01] Observe that the model is accelerated when the body parts in the head are combined. |
| **Cleanup**     | -                                |

### 2.51.SYSO.OBP.02

| TC_ID           | SYSO.OBP.02                      |
|-----------------|----------------------------------|
| **Purpose**     | Observe the effect of combining and reducing the body parts existing in the arm to the speed of the model. |
| **Priority**    | High                             |
| **Estimated Time Needed** | 3-10 Seconds            |
| **Dependency**  | Output stride parameter test cases should pass.|
| **Setup**       | Bodypix model should be loaded.  |
| **Procedure**   | [A01] Enter to app. <br> [A02] Start the game. <br> [A03] Click shoot button. <br> [V01] Observe that the model is accelerated when the body parts in the arm are combined. |
| **Cleanup**     | -                                |

### 2.52.SYSO.OBP.03

| TC_ID           | SYSO.OBP.03                      |
|-----------------|----------------------------------|
| **Purpose**     | Observe the effect of combining and reducing the body parts existing in the leg to the speed of the model. |
| **Priority**    | High                             |
| **Estimated Time Needed** | 3-10 Seconds            |
| **Dependency**  | Output stride parameter test cases should pass.|
| **Setup**       | Bodypix model should be loaded.  |
| **Procedure**   | [A01] Enter to app. <br> [A02] Start the game. <br> [A03] Click shoot button. <br> [V01] Observe that the model is accelerated when the body parts in the leg are combined. |
| **Cleanup**     | -                                |

### 2.53.SYSO.LLV.01

| TC_ID           | SYSO.LLV.01                      |
|-----------------|----------------------------------|
| **Purpose**     | User’s location permission not granted |
| **Priority**    | High                             |
| **Estimated Time Needed** | 10 seconds              |
| **Dependency**  | Login test cases should pass.    |
| **Setup**       | Database connection should be setup. |
| **Procedure**   | [A01] Go to login page. <br> [A02] Do not give location permission to application. <br> [V01] Observe that a warning appears indicating that the user has not given permission. |
| **Cleanup**     | The utilization of acquired GPS data in the game. |

### 2.54.SYSO.LLV.02

| TC_ID           | SYSO.LLV.02                      |
|-----------------|----------------------------------|
| **Purpose**     | User’s location permission granted and getting latitude and longitude values correctly |
| **Priority**    | High                             |
| **Estimated Time Needed** | 10 seconds              |
| **Dependency**  | Login test cases should pass.    |
| **Setup**       | Database connection should be setup. |
| **Procedure**   | [A01] Go to login page. <br> [A02] Give location permission to application. <br> [A03] Taking latitude and longitude values correctly. <br> [V01] Observe that the message is sent indicating that the user’s information has been correctly obtained. |
| **Cleanup**     | The utilization of acquired GPS data in the game. |

### 2.55.SYSO.LLV.03

| TC_ID           | SYSO.LLV.03                      |
|-----------------|----------------------------------|
| **Purpose**     | User’s location permission granted and getting latitude and longitude values incorrectly |
| **Priority**    | High                             |
| **Estimated Time Needed** | 10 seconds              |
| **Dependency**  | Login test cases should pass.    |
| **Setup**       | Database connection should be setup. |
| **Procedure**   | [A01] Login test cases should pass. <br> [A02] Give location permission to application. <br> [A03] Taking latitude and longitude values incorrectly. <br> [V01] Observe that the warning message is sent indicating that the user’s information has been incorrectly obtained. |
| **Cleanup**     | The utilization of acquired GPS data in the game. |

### 2.56.SYSO.HIC.01

| TC_ID           | SYSO.HIC.01                      |
|-----------------|----------------------------------|
| **Purpose**     | User’s location permission not granted |
| **Priority**    | Medium                           |
| **Estimated Time Needed** | 10 Seconds              |
| **Dependency**  | Login test cases should pass.    |
| **Setup**       | Database connection should be setup. |
| **Procedure**   | [A01] Go to login page. <br> [A02] Do not give location permission to application. <br> [V01] Observe that a warning appears indicating that the user has not given permission. |
| **Cleanup**     | The utilization of acquired GPS data in the game. |

### 2.57. SYSO.HIC.02

| TC_ID           | SYSO.HIC.02                       |
|-----------------|-----------------------------------|
| **Purpose**     | User’s location permission granted and getting heading values from compass correctly |
| **Priority**    | Medium                            |
| **Estimated Time Needed** | 10 Seconds               |
| **Dependency**  | Login test cases should pass.     |
| **Setup**       | Database connection should be setup. |
| **Procedure**   | [A01] Go to login page. <br> [A02] Give location permission to application. <br> [A03] Take heading values correctly from compass of the mobile phone. <br> [V01] Observe that the message is sent indicating that the user’s heading information has been correctly obtained. |
| **Cleanup**     | The utilization of acquired heading data in the game. |

### 2.58. SYSO.HIC.03

| TC_ID           | SYSO.HIC.03                       |
|-----------------|-----------------------------------|
| **Purpose**     | User’s location permission granted and getting heading values from compass incorrectly |
| **Priority**    | Medium                            |
| **Estimated Time Needed** | 10 Seconds               |
| **Dependency**  | Login test cases should pass.     |
| **Setup**       | Database connection should be setup. |
| **Procedure**   | [A01] Go to login page. <br> [A02] Give location permission to application. <br> [A03] Take heading values incorrectly from compass of the mobile phone. <br> [V01] Observe that the warning message is sent indicating that the user’s heading information has been incorrectly obtained. |
| **Cleanup**     | The utilization of acquired heading data in the game. |

### 2.59. SYSO.CD.01

| TC_ID           | SYSO.CD.01                       |
|-----------------|----------------------------------|
| **Purpose**     | User’s location permission not granted |
| **Priority**    | Medium                           |
| **Estimated Time Needed** | 10 Seconds              |
| **Dependency**  | Login test cases should pass.    |
| **Setup**       | Database connection should be setup. |
| **Procedure**   | [A01] Go to login page. <br> [A02] Do not give location permission to application. <br> [V01] Observe that a warning appears indicating that the user has not given permission. |
| **Cleanup**     | The utilization of acquired GPS data in the game. |

### 2.60. SYSO.CD.02
| TC_ID           | SYSO.CD.02                                           |
|-----------------|------------------------------------------------------|
| **Purpose**     | User’s location permission granted and getting two latitude and longitude values correctly |
| **Priority**    | Medium                                               |
| **Estimated Time Needed** | 10 Seconds                                  |
| **Dependency**  | Login test cases should pass.                        |
| **Setup**       | Database connection should be setup.                 |
| **Procedure**   | [A01] Go to login page. <br> [A02] Give location permission to application. <br> [A03] Take two latitude and longitude values correctly. <br> [V01] Observe that the message is sent indicating that the users’ information has been correctly obtained. |
| **Cleanup**     | The utilization of acquired GPS data in the game.    |

### 2.61. SYSO.CD.03
| TC_ID           | SYSO.CD.03                                           |
|-----------------|------------------------------------------------------|
| **Purpose**     | User’s location permission granted and getting one latitude and longitude values correctly and the other latitude and longitude values incorrectly |
| **Priority**    | Medium                                               |
| **Estimated Time Needed** | 10 Seconds                                  |
| **Dependency**  | Login test cases should pass.                        |
| **Setup**       | Database connection should be setup.                 |
| **Procedure**   | [A01] Go to login page. <br> [A02] Give location permission to application. <br> [A03] Take one latitude and longitude value correctly and the other one incorrectly. <br> [V01] Observe that the warning message is sent indicating that the one user’s information has been incorrectly obtained. |
| **Cleanup**     | The utilization of acquired GPS data in the game.    |

### 2.62. SYSO.CD.04
| TC_ID           | SYSO.CD.04                                           |
|-----------------|------------------------------------------------------|
| **Purpose**     | User’s location permission granted and getting two latitude and longitude values incorrectly |
| **Priority**    | Medium                                               |
| **Estimated Time Needed** | 10 Seconds                                  |
| **Dependency**  | Login test cases should pass.                        |
| **Setup**       | Database connection should be setup.                 |
| **Procedure**   | [A01] Go to login page. <br> [A02] Give location permission to application. <br> [A03] Take two latitude and longitude values incorrectly. <br> [V01] Observe that the message is sent indicating that the users’ information has been incorrectly obtained. |
| **Cleanup**     | The utilization of acquired GPS data in the game.    |

### 2.63. SYSO.CD.05
| TC_ID           | SYSO.CD.05                                           |
|-----------------|------------------------------------------------------|
| **Purpose**     | Users’ location values are correct and calculating distance correctly |
| **Priority**    | Medium                                               |
| **Estimated Time Needed** | 10 Seconds                                  |
| **Dependency**  | Login test cases should pass.                        |
| **Setup**       | Database connection should be setup.                 |
| **Procedure**   | [A01] Go to login page. <br> [A02] Give location permission to application. <br> [A03] Take heading values incorrectly from compass of the mobile phone. <br> [A04] Calculate distance with haversine formula. <br> [A05] Compare the calculated distance with the actual distance to verify its accuracy. <br> [V01] Observe that the message is sent indicating that the distance information has been correctly obtained. |
| **Cleanup**     | The utilization of acquired distance information in the game. |

### 2.64. SYSO.CD.06
| TC_ID           | SYSO.CD.06                                           |
|-----------------|------------------------------------------------------|
| **Purpose**     | Users’ location values are correct and calculating distance incorrectly |
| **Priority**    | Medium                                               |
| **Estimated Time Needed** | 10 Seconds                                  |
| **Dependency**  | Login test cases should pass.                        |
| **Setup**       | Database connection should be setup.                 |
| **Procedure**   | [A01] Go to login page. <br> [A02] Give location permission to application. <br> [A03] Take heading values incorrectly from compass of the mobile phone. <br> [A04] Calculate distance with haversine formula. <br> [A05] Compare the calculated distance with the actual distance to verify its accuracy. <br> [V01] Observe that the warning message is sent indicating that the distance information has been incorrectly obtained. |
| **Cleanup**     | The utilization of acquired distance information in the game. |

## 3. Test Results

### 3.1. User Operation Results

| TC_ID      | Priority | Date Run   | Result | Explanation                                |
|------------|----------|------------|--------|--------------------------------------------|
| UO.SFR.01  | Medium   | 13.03.2024 | Pass   | pop up screen closed after request sent.    |
| UO.SFR.02  | Medium   | 13.03.2024 | Pass   | System displays warning message.            |
| UO.VFR.01  | Medium   | 13.03.2024 | Pass   | System opens pop up screen.                 |
| UO.VFR.02  | Medium   | 13.03.2024 | Pass   | System opens pop up screen but it is empty. |
| UO.CLO.01  | High     | 13.03.2024 | Pass   | Create Lobby operation was successful.      |
| UO.JL.01   | High     | 04.04.2024 | Pass   | Join Lobby operation was successful.        |
| UO.JL.02   | High     | 04.04.2024 | Pass   | Join Lobby operation was successful.        |
| UO.RG.01   | High     | 24.05.2024 | Pass   | Register operation was successful.          |
| UO.RG.02   | High     | 24.05.2024 | Pass   | Observed a warning message.                 |
| UO.RG.03   | High     | 24.05.2024 | Pass   | Observed a warning message.                 |
| UO.LG.01   | High     | 24.05.2024 | Pass   | Login operation was successful.             |
| UO.LG.02   | High     | 24.05.2024 | Pass   | Observed a warning message.                 |
| UO.LG.03   | High     | 24.05.2024 | Pass   | Observed a warning message.                 |

### 3.2. System Operation Results

| TC_ID       | Priority | Date Run   | Result       | Explanation                                                                 |
|-------------|----------|------------|--------------|-----------------------------------------------------------------------------|
| SYSO.RTF.01 | High     | 14.02.2024 | Pass         | Observed that the camera is working properly.                               |
| SYSO.RTF.02 | High     | 14.02.2024 | Pass         | Observed that the camera was not working and app closed.                    |
| SYSO.RTF.03 | High     | 14.02.2024 | Pass         | Observed that the camera is working properly and the real-time frame received from the camera. |
| SYSO.PB.01  | High     | 27.02.2024 | Mostly Pass  | Observed that model correctly segments body, rarely segmentation does not segment correctly. |
| SYSO.HPP.01 | High     | 18.03.2024 | Mostly Pass  | Observed that model correctly determines hit part of the human body. In rare cases, the model may be misidentified. |
| SYSO.LLV.02 | High     | 18.02.2024 | Pass         | Observed a message appears that the user’s latitude and longitude values have been correctly obtained. |
| SYSO.HIC.02 | Medium   | 25.02.2024 | Pass         | Observed a message appears that the user’s heading values have been correctly obtained. |
| SYSO.CD.02  | Medium   | 25.02.2024 | Pass         | Observed a message appears that the users’ information has been correctly obtained. |
