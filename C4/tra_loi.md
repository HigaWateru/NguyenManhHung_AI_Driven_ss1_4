# Trả lời bài C4 - Quay lui mà giữ dòng của mình

## 1. Dựng repo luyện tập

Trong thư mục `C4/starter`:
```bash
node tao_repo.js
```
Kết quả:
```text
Đã dựng repo todo-c4:
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

## 2. Kiểm tra các tệp đã thay đổi và phân biệt phần của Nam với phần của agent

Trong thư mục `C4/todo-c4`:
```bash
git status --short
```
Kết quả:
```text
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

Xem chi tiết thay đổi bằng `git diff`:
```bash
git diff
```
Kết quả cho thấy:
- `src/app.js`: Nam thêm 1 dòng `+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));` → **cần giữ lại**.
- `src/tasks.js`: Agent đổi trường `due` thành `dueDate` ở cả T1, T2, T3 → **cần bỏ**.
- `test/filters.test.js`: Agent sửa kết quả mong đợi của test đầu từ `'T1'` thành `''` → **cần bỏ**.

Chạy thử `npm test` lúc đầu:
```bash
npm test
```
Kết quả: `tests 4`, `pass 2`, `fail 2`.

## 3. Quay lui riêng các tệp agent sửa (không dùng `git restore .`)

```bash
git restore src/tasks.js test/filters.test.js
```

Kiểm tra lại trạng thái và diff:
```bash
git status --short
```
Kết quả:
```text
 M src/app.js
```

```bash
git diff
```
Kết quả: chỉ còn đúng dòng của Nam trong `src/app.js`:
```diff
+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
```

Chạy lại test:
```bash
npm test
```
Kết quả:
```text
ℹ tests 4
ℹ pass 4
ℹ fail 0
```

## 4. Commit dòng của Nam và kiểm tra kết quả cuối

```bash
git add src/app.js
git commit -m "In thời điểm cập nhật"
```
Kết quả:
```text
[main 9b75f6b] In thời điểm cập nhật
 1 file changed, 1 insertion(+)
```

Kiểm tra lại lịch sử commit và trạng thái working tree:
```bash
git log --oneline
```
Kết quả:
```text
9b75f6b In thời điểm cập nhật
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

```bash
git status --short
```
Kết quả: không in gì (working tree sạch).

```bash
npm test
```
Kết quả: `tests 4`, `pass 4`, `fail 0`.
