# 🚀 Serverless Employee Management API (AWS)

A serverless REST API built using AWS that manages employee records with full CRUD functionality.  
The backend is implemented with **AWS Lambda (Python)** and exposed through **API Gateway**, with employee data stored in **DynamoDB**.

---

## 🏗️ Architecture

User → API Gateway → Lambda (IAM Role) → DynamoDB
<img width="1362" height="652" alt="Screenshot 2026-02-24 at 12 46 31 PM" src="https://github.com/user-attachments/assets/8bde8dda-3f96-4df1-b0ae-c79645b1fe98" />

---

## ✨ Features

✅ Get all employees  
✅ Get single employee  
✅ Create employee  
✅ Update employee (PATCH)  
✅ Delete employee  
✅ Health/status endpoint  
✅ Fully serverless and scalable  

---

## 📂 API Endpoints

| Endpoint | Method | Description |
|--------|--------|-------------|
| /employees | GET | Fetch all employees |
| /employee | GET | Fetch single employee |
| /employee | POST | Create employee |
| /employee | PATCH | Update employee |
| /employee | DELETE | Delete employee |
| /status | GET | Health check endpoint |

---

## 🛠️ AWS Services Used

- API Gateway
- AWS Lambda (Python)
- DynamoDB
- IAM

---

## 📦 Data Model (DynamoDB)

| Attribute | Description |
|---------|-------------|
| id | Employee ID |
| name | Employee name |
| salary | Employee salary |
| designation | Employee role |

---

## ⚙️ Deployment Steps

### 1️⃣ Create DynamoDB Table
- Partition key: `id`

### 2️⃣ Create Lambda Function
- Runtime: Python
- Attach IAM role with DynamoDB access
- Upload backend code

### 3️⃣ Configure API Gateway
- Create resources and methods
- Integrate with Lambda
- Deploy stage

---

## 📡 Example Request

### Create Employee
```bash
POST /employee

{
  "id": "101",
  "name": "John",
  "salary": "5000",
  "designation": "Developer"
}
