## 1. Quy tắc commit
```
<type> (<scope>): <subject>

- Thêm tính năng mới (features): feat => ex: git commit -m "feat (employeeServiceImpl): Thêm function xóa nhân viên theo employeeId"

- Sửa lỗi: fix => ex: git commit -m "fix (Employee): sửa logic cập nhật bank info của employee"

- Tài liệu hóa: docs => ex: git commit -m "docs(EmployeeController): thêm annotation @ApiResponse (swagger) vào file EmployeeController.java"

- Format code: style => ex: git commit -m "style(SecurityConfig): format code trong file SecurityConfig.java"

- Refactor code: refactor => ex: git commit -m "refactor(Employee): Refactor tên biến employeePhoneNumber (old) => phoneNumber (new)"

- Thêm unit test/sửa unit test: test => ex: git commit -m "test(employee): thêm unit test getEmployeeByIdShouldReturnFalse cho function getEmployeeById trong file EmployeeServiceImpl.java"

- Thêm/sửa dependencies, update version dependencies: chore => ex: git commit -m "chore(pom.xml): thêm dependency nimbus-jwt vào pom.xml"

- Cập nhật schema: migrate => ex: git commit -m "migrate (V1_Initialize_Schema.sql): thêm status (boolean) cho bảng Account"
```
## 2. Work flow

```
main     → branch ổn định, không push trực tiếp
dev      → branch phát triển chung (mỗi ngày update)
feature/ → mỗi người 1 tính năng = 1 branch riêng
bugfix/  → sửa lỗi
hotfix/  → sữa lỗi gấp/ưu tiên
migrate/ → update schema version

1. Pull code mới nhất từ dev
2. Tạo branch mới (feature/…)
3. Code → Commit → Push
4. Tạo Pull Request vào dev
5. Review + Fix
6. Lead merge vào dev
7. Cuối sprint → merge dev → main

Quy tắc đặt tên branch:
feature/<tên-sinh-viên>/<tính-năng>
bugfix/<tên>/<mô-tả-lỗi>
hotfix/<tên>/<mô-tả>

Flow làm việc hàng ngày:
1. [Đầu ngày] git checkout dev
2. git pull origin dev
3. git checkout -b featues/tên-người-làm/tên-task-hoặc-function-mới
4. Code và commit thưởng xuyên, viết commit có ý nghĩa, nên viết theo covention <type> (<scope>): message, nên "git add [tên files]" thay vì "git add ."
5. Code, test và commit xong tast/function => git push -u origin featues/tên-người-làm/tên-task-hoặc-function
6. Lên github mở pull request để merge vào nhánh dev
7. Review chéo và merge branch features vào dev
8. Cuối sprint, merge dev vào main
```