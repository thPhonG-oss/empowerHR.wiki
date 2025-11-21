# Module 1: Profile Management

## 1. API tạo hồ sơ nhân viên
### 1.1. Request
- http method: post
- endpoint: /api/v1/admin/employees
- Request Body:
```json
{
    "employeeName": "Nguyen Thanh Phong",
    "identityCard": "0832041005102",
    "address": "Ben Tre",
    "dateOfBirth": "2004-10-20",
    "gender": "Male",
    "email": "phong122@gmail.com",
    "phoneNumber": "0342313472",
    "taxCode": "418907245-243",
    "positionId": 1,
    "departmentId": 1,
    "bankName": "Agribank",
    "bankBranch": "Chi nhanh Binh Thanh",
    "bankAccountNumber": "134147025472039548",
    "roles": ["INTERN"]
}
```
### 1.2. Response
Trường hợp 1: Tạo profile thành công
- Response: 201 CREATED
- Response Body:
```json
{
    "status": 1000,
    "message": "Success",
    "data": {
        "employeeId": 54,
        "employeeCode": "NV00054",
        "employeeName": "Nguyen Thanh Phong",
        "identityCard": "0832041005102",
        "address": "Ben Tre",
        "dateOfBirth": "2004-10-20",
        "gender": "Male",
        "email": "phong122@gmail.com",
        "phoneNumber": "0342313472",
        "startingDate": "2025-11-21",
        "isActive": true,
        "createdAt": "2025-11-21T20:41:22.9974311",
        "updatedAt": "2025-11-21T20:41:22.9974311",
        "taxCode": "418907245-243",
        "pointBalance": null,
        "position": {
            "positionId": 1,
            "positionName": "CEO"
        },
        "department": {
            "departmentId": 1,
            "departmentName": "Ban Giám Đốc"
        },
        "bank": {
            "bankId": 34,
            "bankName": "Agribank",
            "branch": "Chi nhanh Binh Thanh",
            "bankAccountNumber": "134147025472039548",
            "createdAt": "2025-11-21T20:41:22.9923786",
            "updatedAt": "2025-11-21T20:41:22.9923786"
        },
        "account": {
            "accountId": 52,
            "username": "NV00054",
            "createdAt": "2025-11-21T20:41:23.0512945",
            "updatedAt": "2025-11-21T20:41:23.0512945",
            "roles": [
                {
                    "name": "INTERN",
                    "permissions": [
                        {
                            "name": "VIEW_RUNNING_ACTIVITY"
                        },
                        {
                            "name": "CREATE_REQUEST"
                        },
                        {
                            "name": "VIEW_ATTENDANCE"
                        },
                        {
                            "name": "VIEW_EMPLOYEE"
                        },
                        {
                            "name": "VIEW_REQUEST"
                        }
                    ]
                }
            ]
        }
    }
}
```
Trường hợp 2: Employee already exists
```json
{
    "code": "1016",
    "message": "Employee already exists"
}
```
Trường hợp 3: Bank account already exists
```json
{
    "code": "1017",
    "message": "Bank account already exists"
}
```