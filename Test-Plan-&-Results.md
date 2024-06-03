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
