### 查看某行历史
    git blame [-L num] file
例如：`git blame -L 8, +4 main.c`查看main.c从第8行起后边4行的commit历史

### 添加第三方repo
    git submodule

### 从历史中剔除某个文件
    git filter-branch

### 二分查找
    git bisect

### 对某一提交进行修改
checkout 到这个 commit，进行修改。add 后，使用 `git commit --amend` 进行提交，这样 push 到 gerrit 上后，就更新了原先这个提交所对应 change-id 的内容。

    
