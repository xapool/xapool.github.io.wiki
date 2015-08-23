##split/cat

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
