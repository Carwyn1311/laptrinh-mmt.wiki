### Note: Nếu dùng ssh báo lỗi: Unable to negotiate with 172.16.100.142 port 22: no matching host key type found. Their offer: ssh-rsa add thêm đoạn config sau vào file config:
---------------------------
 Host ops.nccsoft.vn
     User git
     PubkeyAcceptedAlgorithms +ssh-rsa
     HostkeyAlgorithms +ssh-rsa
---------------------------
### Tạo nhánh mới từ master cho bài tập Todo, từ timesheet-tutorial cho bài tập Timesheet theo format: <your-name>/<tutorial-name> - đây sẽ là nhánh chính của bạn. Ví dụ:
git checkout -b phuc.letrong/todo
------
git checkout -b phuc.letrong/timesheet

### Push nhánh chính của bạn lên remote repository. Ví dụ:
git push origin phuc.letrong/todo

### Tạo nhánh mới theo feature mà bạn đang làm từ nhánh chính. Ví dụ:
git checkout -b phuc.letrong/todo-integrate-api

### Làm việc trên nhánh theo feature, add thay đổi, commit rồi push lên remote repository
git add .

git commit -m "Integrate api get/edit/create/delete for todo app"

git push origin phuc.letrong/todo-integrate-api