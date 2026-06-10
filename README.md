# SwagStore

SwagStore là ứng dụng thương mại điện tử nhỏ bằng Node.js + Express + Handlebars, có chức năng đăng nhập, giỏ hàng, đặt hàng, quản lý sản phẩm cho staff và kiểm thử bằng Jest.

## Tính năng chính

- Đăng ký / đăng nhập / phân quyền `customer` và `staff`
- Xem sản phẩm, lọc theo danh mục / loại, sắp xếp giá / tên
- Giỏ hàng và thanh toán đơn giản
- Lịch sử đơn hàng cho người dùng
- Staff có thể thêm, sửa, xóa sản phẩm và tạo đơn cho khách hàng
- CI/CD bằng GitHub Actions với test và coverage

## Tài khoản demo

Staff:
- Email: `staff@swagstore.test`
- Mật khẩu: `Staff@123`

Customer:
- Email: `customer@swagstore.test`
- Mật khẩu: `Customer@123`

## Cách chạy local

```bash
npm install
npm start
```

Mở trình duyệt tại:

```text
http://localhost:3000
```

## Chạy kiểm thử

```bash
npm test
npm run test:coverage
```

Kết quả hiện tại đã được xác nhận: 9/9 test suite passed, 138/138 tests passed.

Coverage HTML được sinh tại:

```text
coverage/lcov-report/index.html
```

## CI/CD

Workflow chính nằm tại:

```text
.github/workflows/ci.yml
```

Các job chính:
- `lint`: kiểm tra cú pháp JavaScript
- `test`: chạy Jest và xuất coverage
- `build`: kiểm tra app khởi động được và đóng gói artifact
- `deploy`: tự deploy khi push lên `main` nếu có secret phù hợp

## Deploy

### Render
- Dùng file `render.yaml`
- Build command: `npm ci`
- Start command: `npm start`
- Cần thêm secret `RENDER_DEPLOY_HOOK_URL` nếu muốn tự động deploy qua GitHub Actions

### Railway
- Dùng `railway.json` hoặc `Procfile`
- Cần thêm secret `RAILWAY_TOKEN` nếu muốn tự động deploy qua GitHub Actions
