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

### 删除file外所有的文件
`ls | grep -v file | xargs rm -rf`
