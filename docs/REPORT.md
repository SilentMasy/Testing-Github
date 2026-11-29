# Project Report: Version Control with Git & GitHub

## 1. Project Overview

### Project Description
<!-- Brief description of the website: theme, content, pages -->
- Dự án gồm 4 người hợp tác thực hiện xây dựng một website tĩnh đơn giản có 5 trang HTML, chứa nội dung ý nghĩa và thanh điều hướng lên kết tất cả các trang còn lại.
- Website được quản lý bằng Git và tổ chức trên GitHub, giúp các thành viên làm quen với quy trình làm việc nhóm trên GitHub khi thực hiện một dự án.
- Nội dung các trang:
    1. Trang giới thiệu:  
        - Chứa thông tin chung của các thành viên nhóm 5
        - Chứa thanh điều hướng đến bốn trang cá nhân
    2. Bốn trang cá nhân của các thành viên:  
        - Chứa thông tin chi tiết: tên, MSSV, sở thích  
        - Chứa thanh điều hướng đến bốn trang còn lại
        - Mỗi trang do mỗi thành viên đảm nhận thiết kế


### Team Members
<!-- Name, student ID, GitHub account of each member -->
Tên|MSSV|Tài khoản GitHub
-|-|-
Đào Nhật Tân|25127136|putindao
Trần Khánh Đăng|25127290|kdang1209 và khanhdang
Lê Nguyễn Bảo Minh|25127093|lnbminh-web
Trần Minh Thạch|25127497|SilentMasy

### Links
- GitHub repository: https://github.com/SilentMasy/Testing-Github
- GitHub Pages: https://silentmasy.github.io/Testing-Github/

---

## 2. Team Contributions

Tên|Công việc|Đóng góp|Bằng chứng
-|-|-|-
Đào Nhật Tân|Task 1, 2, 3, 4, 6, 7|Tạo file Page-Tân.html, ghi bằng chứng sử dụng lệnh git, xử lý merge conflict, tạo 7 commit, hỗ trợ README và REPORT|[commits](images/tanCommits.png), [PR #2](images/tanPR1.png), [PR #6](images/tanPRmergeConflict.png)
Trần Khánh Đăng|Task 1, 2, 3, 5, 6, 7|Tạo file khanhdang.html, ghi bằng chứng sử dụng lệnh git, xử lý revert commit, tạo 6 commit, hỗ trợ README và REPORT|[commits](images/dangCommits.png), [PR #4](images/dangPR1.png), [PR #7](images/dangPPrevertCommit.png)
Lê Nguyễn Bảo Minh|Task 1, 2, 3, 5, 6, 7|Tạo file page-bao-minh.html, ghi bằng chứng sử dụng lệnh git, xử lý revert commit, tạo 6 commit, hỗ trợ README và REPORT|[commits](images/minhCommits.png), [PR #1](images/minhPR1.png), [PR #5](images/minhPRrevertCommit.png)
Trần Minh Thạch|Task 1, 2, 3, 4, 6, 7|Tạo repo và các file README, .gitignore, CHANGELOG; tạo file index.html và tmt.html, ghi bằng chứng sử dụng lệnh git, xử lý revert commit, tạo 9 commits, ghi nội dung README và REPORT|[commits](images/thachCommits.png), [PR #3](images/thachPR1.png), [PR #8](images/thachPRmergeConflict.png)
---

## 3. Implementation and Evidence

### Task 1. Setting Up the Repository and Managing Commits
**Work completed:**
<!-- What your group did -->
- Nhóm đã tạo repository tên "Testing-Github", tạo file README.md, CHANGELOG.md, .gitignore và đẩy lên GitHub.
- Các thành viên đều đã tải Git, kết nối với "Testing-Github" và sử dụng các lệnh git add, git commit, git push, git status, git log, git show, and git diff ít nhất một lần.

**Evidence:**
<!-- Screenshots (docs/images/), GitHub links, Git command outputs -->
- Initiate commit: https://github.com/SilentMasy/Testing-Github/commit/c3d5ccccc04d073c859c8d3d6ea281acf6b40422
- Add first files: https://github.com/SilentMasy/Testing-Github/commit/17e7421937ac7a8d7f3448966df435a39c384227
- Các thành viên sử dụng lệnh Git:
    - Tân: 
        - [git config](images/git-config.png)
        - [git status & diff](images/git-status-diff.png)
        - [git commit & log & push](images/add-commit-log-push.png)
    - Minh: 
        - [git status](images/minhGitStatus.png)
        - [git log](images/minhGitLog.png)
        - [git show](images/minhGitShow.png)
        - [git diff](images/minhGitDiff.png)
        - git add & commit: [#1](images/minhGitCommit0.png), [#2](images/minhGitCommit1.png), [#3](images/minhGitCommit2.png), [#4](images/minhGitCommit3.png)
        - [git push](images/minhGitPush.png)
    - Đăng:
        - [git status & git log](images/dangGitStatusLog.png)
        - git show: [#1](images/dangGitShow1.png), [#2](images/dangGitShow2.png)
        - [git diff](images/dangGitDiff.png)
        - git add & commit: [#1](images/dangGitCommit0.png), [#2](images/dangGitCommit1.png), [#3](images/dangGitCommit2.png), [#4](images/dangGitCommit3.png)
        - [git push](images/dangGitPush.png)
    - Thạch:
        - [git status](images/thachGitStatus.png)
        - [git log](images/thachGitLog.png)
        - [git show](images/thachGitShow.png)
        - [git diff](images/thachGitDiff.png)
        - [git add & commit](images/thachGitAddCommit.png)
        - [git push](images/thachGitPush.png)

**Result:**
<!-- Outcome of the task -->
- Tạo được môi trường GitHub để các thành viên hợp tác làm việc và quản lý
- Các thành viên đều đã có cơ hội làm quen với lệnh Git và repository
- Các thành viên đều đóng góp hơn 3 commit

---

### Task 2. Working with Branches
**Work completed:**
- Tất cả thành viên nhóm đã clone repository về máy, tạo và làm việc trên các branch khác nhau

**Evidence:**
- Ảnh dùng git clone:
    - Tân: [git clone](images/git-clone.png)
    - Minh: [git clone](images/minhGitClone.png)
    - Đăng: [git clone](images/dangGitClone.png)
    - Thạch: [git clone](images/thachGitClone.png)
- Branches link: https://github.com/SilentMasy/Testing-Github/branches

**Result:**
- Mỗi thành viên đã làm quen và hoàn thành các nhánh để hoàn thiện Website
- Tổng cộng có 10 nhánh đã được tạo
---

### Task 3. Collaborating with Pull Requests
**Work completed:**
- Mỗi thành viên đều xem chéo những thay đổi của một thành viên khác và comment
- Nhóm đã hoàn thành merge các pull request chính để hoàn thiện Website
**Evidence:**
- Comments: [Tân](images/pr3-review-comment_approved.png), [Minh](images/minhComment.png), [Đăng](images/dangComment.png), [Thạch](images/thachComment.png)
- Merged pull requests: [Tân](images/pr2-review-merged.png), [Minh](images/minhMerge.png), [Đăng](images/dangMerge.png), [Thạch](images/thachMerge.png)

**Result:**
- Tạo được 4 pull request để hoàn thiện Website
- Tổng cộng có 4 comment chính đã được review
---

### Task 4. Resolving a Merge Conflict
**Work completed:**
- 2 thành viên đã tạo và giải quyết một tình huống merge conflict tại dòng 105 ở file index.html
- Mô tả:
    - Title ban đầu [images/titlebandau.png](images/titlebandau.png)
    - Thạch và Tân cùng dùng lệnh ```pull origin main``` để đưa code về máy
    - Thạch tạo branch ```feature/update-title-thach```, Tân tạo branch ```feature/update-title-tan``` và mỗi người cùng chỉnh sửa theo một nội dung khác nhau ở dòng 105 tại file index.html:
        - Commit của Thạch: [images/thachMergeConflictCommit.png](images/thachMergeConflictCommit.png)
        - Commit của Tân: [images/update-tittle-branch-push.png](images/update-tittle-branch-push.png)
    - Sau khi Thạch tạo Pull Request và Tân Merge nhánh ```update-title-thach``` vào main ([PR #6 merged](images/pr6-approved-merged.png)), Tân tiếp tục tạo Pull Request.
    - Thạch Merge nhánh của Tân vào main và không có gì xảy ra, khi log lịch sử thì lại không thấy commit của Tân: [images/afterMergeConflict.png](images/afterMergeConflict.png)
    - Tân dùng lệnh ```git merge``` và ```git status```, phát hiện cảnh báo lỗi Merge Conflict: [images/mergeConflictError.png](images/mergeConflictError.png)
- Giải quyết:
    - Trong đánh dấu [Merge Conflict](images/conflict-markers.png) Tân đã bỏ phần trên của đoạn ```<<<<<<<, =======, >>>>>>>``` bằng tay, bỏ các ký hiệu đánh dấu và commit lại ([resolve commit](images/resolve-commit-push.png))
    - Tân tạo Pull Request và không còn lỗi Merge Conflict: [images/pr8-created.png](images/pr8-created.png) 


**Evidence:**
- Merge Conflict error: [images/mergeConflictError.png](images/mergeConflictError.png)
- Merge Conflict marker: [images/conflict-markers.png](images/conflict-markers.png)
- Merge Conflict resolved: 
    - [images/mergeConfictResolved.png](images/mergeConfictResolved.png)
    - [images/git-log-graph.png](images/git-log-graph.png)

**Result:**
- Conflict đã được xử lý hoàn toàn

---

### Task 5. Reverting a Commit
**Work completed:**
- Minh tạo nhánh `feature/nav-error`, cố ý đổi một link điều hướng thành đường dẫn sai, commit `Change navigation link (faulty)` ([PR #5](images/nav_error_PR_merged.png)) và merge vào `main`.
- Đăng xác định commit lỗi bằng `git log`, tạo nhánh `revert/nav-error`, chạy `git revert c811c4c` và merge qua PR #7.
- Cả nhóm mở lại website để kiểm tra điều hướng.

**Evidence:**
- Commit lỗi: [images/nav_error_commit_push.png](images/nav_error_commit_push.png)
- PR #5 (tạo lỗi): [images/nav_error_PR_merged.png](images/nav_error_PR_merged.png)
- Commit revert: [images/git_push_branch_nav-error.png](images/git_push_branch_nav-error.png)
- PR #7 (revert): [images/merge_after_revert_commit.png](images/merge_after_revert_commit.png)
- Lịch sử Git:
    - Before revert: [images/revert_log_before.png](images/revert_log_before.png)
    - After revert: [images/revert_log.png](images/revert_log.png)
- Website sau khi revert: [images/website_after_revert.png](images/website_after_revert.png)

**Result:**
- Commit lỗi được hoàn tác bằng một commit revert mới (lịch sử không bị xóa hay viết lại). Link điều hướng hoạt động đúng trở lại.

---

### Task 6. Preparing a Release and Deploying the Website
**Work completed:**
- Nhóm đã cập nhật `README.md` và `CHANGELOG.md` (mục `[1.0.0]`) qua nhánh `docs/release`, [PR #9](images/PR9.png) được review và merge.
- Repository đã được tạo và push tag `v1.0.0` trên `main` bằng lệnh `git tag v1.0.0` và `git push origin v1.0.0`
- Nhóm đã bật GitHub Pages kiểm tra website hoạt động.

**Evidence:**
- Lệnh tag: [images/tagCommand.png](images/tagCommand.png)
- Tag: https://github.com/SilentMasy/Testing-Github/releases/tag/v1.0.0
- PR cập nhật README và CHANGELOG: https://github.com/SilentMasy/Testing-Github/pull/9
- Website: https://silentmasy.github.io/Testing-Github/


![Tag v1.0.0 trên GitHub](images/tagv1.png)
![Cấu hình GitHub Pages](images/githubPageSetting.png)
![Website đã publish](images/website.png)


**Result:**
- Bản release `v1.0.0` đã được đánh dấu bằng Git tag
- Website được xuất bản và truy cập được qua link ở trên

---

### Task 7. Writing the Project Report
**Work completed:**
- Đã tạo `docs/REPORT.md` với cấu trúc báo cáo và nội dung hoàn thiện
- Mỗi thành viên đều bổ sung dòng đóng góp của mình trong bảng Team Contributions và phần Implementation and Evidence cho các task đã thực hiện, kèm ảnh trong `docs/images/`
- Các thay đổi đều qua nhánh riêng và Pull Request

**Evidence:**
- Các commit liên quan đến báo cáo:
  - [Add report structure, overview and team contribution](https://github.com/SilentMasy/Testing-Github/commit/320042d9c4779b971201b4299ef4c9f952783fa4)
  - [Add report section for Task 1, 2, 3, 4](https://github.com/SilentMasy/Testing-Github/commit/5314c2eefb0e72db8afd3cdb408970af11dace22)
  - [Add report section for Task 5](https://github.com/SilentMasy/Testing-Github/commit/a9e4e944b2e964e36aa9fd59c95f2c779adc297b)
  - [Add report section for Task 6](https://github.com/SilentMasy/Testing-Github/pull/10)

![Lịch sử commit của docs/REPORT.md](images/reportLog.png)

**Result:**  
- Báo cáo `docs/REPORT.md` có sẵn trực tiếp trên GitHub với ≥ 3 commit liên quan, mỗi thành viên đều đóng góp, và được liên kết từ `README.md`.