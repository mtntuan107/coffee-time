# 1. Khởi tạo Git trong thư mục của bạn
git init

# 2. Thêm tất cả các file trong folder vào hàng chờ (Staging Area)
git add .

# 3. Lưu lại trạng thái của các file kèm theo lời nhắn
git commit -m "First commit"

# 4. Đổi tên nhánh chính thành 'main' (tên mặc định hiện tại của GitHub)
git branch -M main

# 5. Kết nối folder máy tính với Repository trên GitHub
git remote add origin <URL_REPO_BẠN_ĐÃ_COPY>

# 6. Đẩy toàn bộ code lên GitHub
git push -u origin main