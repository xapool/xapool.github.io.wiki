### split/cat

```sh
#split
split -b 75m input.zip

#merge
cat `ls x*` > reassembled.zip

#check
ls *.zip | xargs md5
MD5 (input.zip) = d760b448595f844b1162eaa3c04f83d8
MD5 (reassembled.zip) = d760b448595f844b1162eaa3c04f83d8
```

### 断开不响应的ssh终端窗口
这是`Ctrl+c`也不管用的，应该使用`~.`组合键，再也不用强暴的kill掉了

### 修改所有文件的时间
`find folder -exec touch -h {} \;`

### 删除 file外 所有的文件
`ls | grep -v file | xargs rm -rf`

### 禁止用户 shell ssh 登陆
对已存在的用户可以使用 `sudo usermod -s /usr/sbin/nologin user` 或 `chsh user -s /usr/sbin/nologin`。在添加用户时同样也可使用 `-s` 项，来指定 shell。

### 禁止用户登陆界面登陆
修改 `/var/lib/AccountsService/users/yourusername` 文件，将其中的 `SystemAccount=false` 修改为 true，但注意，这个文件只用在用户在 GUI 登陆过一次后才会被创建。 

或修改 ` /etc/lightdm/users.conf` 文件，在 `hidden-users` 后追加要隐藏的用户名。

