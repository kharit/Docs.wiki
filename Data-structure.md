## ddUser

| Parameter name       | Type             | Comments |
|----------------------|------------------|----------|
| id                   | String           |          |
| version              | String           |          |
| name                 | [String: String] |          |
| changedAt            |                  |          |
| changedBy            |                  |          |
| toBeApprovedBy       |                  |          |
| approvedBy           |                  |          |
| approvalFlow         | [Int: String]    |          |
| email                | String           |          |
| firstName            | String           |          |
| lastName             | String           |          |
| company              | String           |          |
| position             | String           |          |
| projectPosition      | String           |          |
| currentLoginAttempts | Int              |          |
| locked               | Bool             |          |

## BPM

* id
* version
* name
* changedAt
* changedBy
* toBeApprovedBy
* approvedBy
* approvalFlow

## Solution

* id
* version
* name
* changedAt
* changedBy
* toBeApprovedBy
* approvedBy
* approvalFlow
* title
* codePrefix
* bpmID
* foreword
* afterword

## Tag

* id
* version
* name
* changedAt
* changedBy
* bpmID

## Scenario

* id
* version
* name
* changedAt
* changedBy
* toBeApprovedBy
* approvedBy
* approvalFlow
* tagIDs
* solutionIDs
* bpmID
* highLevelStepID

## Step

* id
* version
* name
* changedAt
* changedBy
* toBeApprovedBy
* approvedBy
* approvalFlow
* tagIDs
* bpmID
* solutionIDs
* scenarioIDs
* stepType
* badge
* connectionIDs
* processDescription
* technicalDescription
* foreword
* afterword
* KUInstruction
* roleID
* systemID

## Connection

* id
* version
* name
* changedAt
* changedBy
* toBeApprovedBy
* approvedBy
* approvalFlow
* tagIDs
* connectionType
* fromID
* toID
* condition

## Role

* id
* version
* name
* changedAt
* changedBy
* toBeApprovedBy
* approvedBy
* approvalFlow

## System

* id
* version
* name
* changedAt
* changedBy
* toBeApprovedBy
* approvedBy
* approvalFlow