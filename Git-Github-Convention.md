#### Quy tắc commit
  <span style="color:red">**type (scope): subjec**</span>
  - Thêm tính năng mới (features): feat => ex: git commit -m "feat (employeeServiceImpl): Thêm function xóa nhân viên theo employeeId"
  - Sửa lỗi: fix => ex: git commit -m "fix (Employee): sửa logic cập nhật bank info của employee"
  - Tài liệu hóa: docs => ex: git commit -m "docs(EmployeeController): thêm annotation @ApiResponse (swagger) vào file EmployeeController.java"
  - Format code: style => ex: git commit -m "style(SecurityConfig): format code trong file SecurityConfig.java"
  - Refactor code: refactor => ex: git commit -m "refactor(Employee): Refactor tên biến employeePhoneNumber (old) => phoneNumber (new)"
  - Thêm unit test/sửa unit test: test => ex: git commit -m "test(employee): thêm unit test getEmployeeByIdShouldReturnFalse cho function getEmployeeById trong file EmployeeServiceImpl.java"
  - Thêm/sửa dependencies, update version dependencies: chore => ex: git commit -m "chore(pom.xml): thêm dependency nimbus-jwt vào pom.xml"
  - Cập nhật schema: migrate => ex: git commit -m "migrate (V1_Initialize_Schema.sql): thêm status (boolean) cho bảng Account"