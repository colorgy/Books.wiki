## 供應商平台

### 新增供應商

`supplier = Supplier.new`，然後填入相關欄位：

- `supplier.name = '全名'`
- `supplier.code = '代碼'`
- `supplier.is_root = false` (是否為可以管理不限供應商、所有資料的 root (系統管理者或整合物流業者)？)
- `supplier.deal_package = false` (是否處理包裹專送訂單 (整合物流業者)？)

### 為供應商開設新帳號

先找到 Supplier：`supplier = Supplier.find_by()`，然後新增 SupplierStaff：`staff = supplier.staffs.build`，再填入資料：

- `staff.username = '必填的登入帳號'`
- `staff.email = '必填的信箱'`
- `staff.password = '必填的密碼'`
- `staff.password_confirmation = '必填的密碼確認'`
- `staff.name = '選填的名字'`
- `staff.admin = true` (是否可以管理供應商 (供應商內最高權限)？)