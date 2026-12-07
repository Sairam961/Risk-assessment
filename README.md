# Experiment No. 5

## AUDITING CLOUD ACTIVITY USING AWS CLOUDTRAIL

### Objective
To audit and monitor cloud activity in AWS using AWS CloudTrail by viewing and analyzing recorded AWS events and identifying important audit information such as user identity, event name, event time, AWS service, region, and operation status.

---

### 1. Requirements
* AWS Account
* Web Browser
* Internet Connection
* Amazon S3 access
* AWS CloudTrail

---

### PART A — ACCESS AWS CLOUDTRAIL

#### Step 1: Login to AWS
1. Open the AWS Management Console.
2. Sign in using your AWS account.
3. In the AWS search bar, type **CloudTrail**.
4. Select **AWS CloudTrail**.

<img width="1280" height="670" alt="image" src="https://github.com/user-attachments/assets/2d1c7ee2-37c2-4d68-a9ef-59ec54c7bc78" />

---

#### Step 2: Open Event History
1. In the CloudTrail navigation menu, select **Event history**.
2. CloudTrail displays recent AWS activity.
3. Review the available events.

The Event History page may display information such as:
* Event time
* Username
* Event name
* Event source
* Resource type
* Resource name

<img width="1280" height="662" alt="image" src="https://github.com/user-attachments/assets/1722a9dc-cb9d-4b41-8356-ecea5e255524" />

---

### PART B — ANALYZE A CLOUDTRAIL EVENT

#### Step 3: Select an Event
1. From the Event History list, select an S3-related event.
2. Click the event to open its details.
3. Examine the event information and the event record/JSON.

For this experiment, a `CreateBucket` event can be used.

---

#### Step 4: Analyze the CreateBucket Event
The `CreateBucket` event indicates that an Amazon S3 bucket creation operation occurred.

Record the following information:

| Parameter | Observation |
| :--- | :--- |
| Event Time | October 31, 2026, 10:07:24 (UTC+05:30) |
| User Name | `d4f87468-c001-70ad-513d-cb3e4d110bf0` |
| Event Name | `CreateBucket` |
| Event Source | `s3.amazonaws.com` |
| AWS Region | `ap-southeast-2` |
| Read-only | `false` |
| Error Code | None (`-`) |
| Activity | S3 bucket creation (`sairam-cloud-storage-001`) |

**Meaning of Important Fields**

| Field | Meaning |
| :--- | :--- |
| Event Time | Time at which the activity occurred |
| User Name | User/identity associated with the activity |
| Event Name | AWS operation that was performed |
| Event Source | AWS service that generated the event |
| AWS Region | Region where the activity occurred |
| Read-only | Indicates whether the event was only a read operation or involved a change |
| Error Code | Indicates whether an error occurred |

<img width="1280" height="668" alt="image" src="https://github.com/user-attachments/assets/3e17df2d-f833-4ef4-bcf3-254f5779d7da" />

<img width="1280" height="671" alt="image" src="https://github.com/user-attachments/assets/6255fa2a-d2ad-4cb1-b41c-15332ad54bb3" />

<img width="1280" height="386" alt="image" src="https://github.com/user-attachments/assets/8e39f3c0-d2aa-48ef-a454-32afe3abea00" />

---

### PART C — IDENTIFY ANOTHER CLOUDTRAIL EVENT

#### Step 5: Select Another Event
1. Return to **CloudTrail → Event history**.
2. Select another event.
3. Open its details.
4. Record the important fields.

For example, an event such as `AutomatedDefaultVpcCreation` may be present. This event is associated with Amazon EC2.

---

#### Step 6: Analyze the Second Event
Record:

| Parameter | Observation |
| :--- | :--- |
| Event Time | October 31, 2026, 09:57:22 (UTC+05:30) |
| User Name | None (`-`) *(Invoked by `ec2.amazonaws.com`)* |
| Event Name | `AutomatedDefaultVpcCreation` |
| Event Source | `ec2.amazonaws.com` |
| AWS Region | `ap-southeast-2` |
| Read-only | `false` |
| Error Code | None (`-`) |
| Activity | Automated default VPC creation |

<img width="1280" height="666" alt="image" src="https://github.com/user-attachments/assets/011a6588-1b31-4e3f-95f7-9484890e556e" />

<img width="1280" height="548" alt="image" src="https://github.com/user-attachments/assets/1f4b99ce-5231-4334-a21f-9f5997359b8d" />

---

### PART D — COMPARE THE EVENTS

#### Step 7: Prepare the Audit Comparison
Compare the two CloudTrail events.

| Parameter | Event 1 | Event 2 |
| :--- | :--- | :--- |
| Event Time | October 31, 2026, 10:07:24 (UTC+05:30) | October 31, 2026, 09:57:22 (UTC+05:30) |
| User Name | `d4f87468-c001-70ad-513d-cb3e4d110bf0` | None (`-`) *(AWS Service: `ec2.amazonaws.com`)* |
| Event Name | `CreateBucket` | `AutomatedDefaultVpcCreation` |
| Event Source | `s3.amazonaws.com` | `ec2.amazonaws.com` |
| AWS Region | `ap-southeast-2` | `ap-southeast-2` |
| Read-only | `false` | `false` |
| Error Code | None (`-`) | None (`-`) |
| Activity | S3 bucket creation | Automated VPC creation |

---

### PART E — SECURITY AUDIT ANALYSIS

#### Step 8: Identify Who, What, When and Where
For each event, identify:

* **WHO?** Who or which identity performed/generated the activity?
* **WHAT?** What AWS operation was performed?
* **WHEN?** At what date and time did the activity occur?
* **WHERE?** In which AWS Region did the activity occur?
* **RESULT?** Was the operation successful or did it generate an error?


**Event 1: `CreateBucket`**
* **WHO?** Federated/SSO user ID `d4f87468-c001-70ad-513d-cb3e4d110bf0` assuming the `AccountFullAccessRole` IAM role.
* **WHAT?** Created an Amazon S3 bucket named `sairam-cloud-storage-001` (`CreateBucket` write operation, `readOnly: false`).
* **WHEN?** October 31, 2026, at 10:07:24 (UTC+05:30) / `2026-10-31T04:37:24Z`.
* **WHERE?** Asia Pacific (Sydney) — `ap-southeast-2`.
* **RESULT?** Successful (No error code; HTTP status `200`).

**Event 2: `AutomatedDefaultVpcCreation`**
* **WHO?** Automated AWS service event invoked directly by Amazon EC2 (`ec2.amazonaws.com`) on behalf of AWS account `251869518919` (no human username).
* **WHAT?** Automatically created a default Virtual Private Cloud (`vpc-0cc3b06098686dd67`) (`AutomatedDefaultVpcCreation` write operation, `readOnly: false`).
* **WHEN?** October 31, 2026, at 09:57:22 (UTC+05:30) / `2026-10-31T04:27:22Z`.
* **WHERE?** Asia Pacific (Sydney) — `ap-southeast-2`.
* **RESULT?** Successful (No error code).
---

#### Step 9: Prepare the Final Audit Table
Students should prepare a final table similar to the following:

| Event Time | User | Event Name | Service | Region | Read-only | Result | Activity |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| October 31, 2026, 10:07:24 (UTC+05:30) | `d4f87468-c001-70ad-513d-cb3e4d110bf0` | `CreateBucket` | Amazon S3 | `ap-southeast-2` | `false` | Success | S3 bucket creation |
| October 31, 2026, 09:57:22 (UTC+05:30) | `ec2.amazonaws.com` (AWS Service) | `AutomatedDefaultVpcCreation` | Amazon EC2 | `ap-southeast-2` | `false` | Success | Automated VPC creation |
---

### PART F — SCREENSHOTS TO SUBMIT
Students should capture the following screenshots:
1. AWS CloudTrail Dashboard
2. CloudTrail Event History
3. CreateBucket Event Details
4. Second CloudTrail Event Details
5. Final Audit/Observation Table

---

### RESULT
The cloud activities in AWS were successfully audited using AWS CloudTrail Event History. Different AWS events were examined based on event time, user identity, event name, event source, AWS Region, read-only status, and error status. The experiment demonstrated how AWS CloudTrail provides an audit trail for monitoring, accountability, and investigation of cloud activities.
