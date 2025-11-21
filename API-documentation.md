### Module 1: Profile Management

### API tạo hồ sơ nhân viên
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