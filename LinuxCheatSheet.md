### 查看硬盘容量命令

```
du -mh . # 人读模式
du . | sort -nr | less
```

### mv 技巧

```
setopt extended_glob
mv -- ^exceptFolder myFolder
```

http://unix.stackexchange.com/questions/63266/mv-folder-avoiding-cannot-move-error

### tar 命令

参考链接：

- [压缩、解压缩的各种命令总结](http://www.jb51.net/LINUXjishu/43356.html)
- [TLCL 归档和备份](http://billie66.github.io/TLCL/book/zh/chap19.html)

**Tar 和其他压缩工具结合的模式**

模式  |说明
----  |----
`-c`  |为文件、目录创建归档文件
`-f`  |指定包文件名
`-czf`|调用 `gzip` 创建 tar 包并压缩
`-xzf`|解压缩 `gzip`
`-cjf`|调用 `bzip2` 创建 tar 包并压缩
`-xjf`|解压缩 `bzip2`
`-cJf`|调用 `xz` 创建 tar 包并压缩
`-xJf`|解压缩 `xz`
`-t*f`|查看包文件，`*` 指代压缩模式

**实例**

```
tar -c*f filename.tar.gz filename
tar -x*f filename.tar.gz
tar -xJf filename.tar.xz -C filename2 # 解压缩到特定目录，需先创建目录
tar -tzf filename.tar.gz 
```

**zip压缩**

```
zip squash.zip file1 file2 file3
zip -r squash.zip dir1
unzip squash.zip
```

参考 [How do I zip/unzip on the unix command line? - Unix & Linux Stack Exchange](http://unix.stackexchange.com/questions/6596/how-do-i-zip-unzip-on-the-unix-command-line)

### 切分命令

切分文本，按行

```
split -dl 10 --additional-suffix=.txt filename 1_100_split # 指定前缀，用 -a 还能指定 几个 0
split -dl 20 --additional-suffix=.txt filename # addtional-suffix 为前缀
```

切分成同样大小的文件

```
split -l $(( $( wc -l < weixin_all.txt ) / 4 + 1 )) weixin_all.txt weixin
```

切分特定的行
```
sed -n '1,10p' filename > newfile
```

切分 pdf 文件，使用 [pdftk 工具](http://linuxcommando.blogspot.jp/2013/02/splitting-up-is-easy-for-pdf-file.html)。

```
sudo apt-get install pdftk
pdftk filename.pdf cat 1 2 3 4 output mynewfile.pdf
pdftk filename.pdf cat 1-2 3-4 output mynewfile.pdf
```

合并 pdf 文件

```
pdftk pg_001.pdf pg_002.pdf output mynewfile.pdf
```

### 循环

```
for i in $( ls);do
echo item: $i
done
```

批量转换文件

```
for i in *.txt
do
	cat *.txt > $(basename $i .txt).html
done
```

### U盘挂载

```
lsblk # 查看当前磁盘
sudo mount /dev/sdb1 /mnt/usb # 挂载
sudo umount /mnt/usb  # 解挂
```

### 字符压缩

```
< filename | tr  -s ' ' > newfile
```

### sed 常用命令

```
sed -i 's/^ *//g' MathLinearBookFreq.csv # 第一个`/`后面是需替换内容，第二个`/`为空，表示删除，`-i` 表示替换原文件
sed -i 's/ /,/g' MathLinearBookFreq.csv # 后面的空格替换成`,`
sed -i '1i/Frequency,Word' head.csv # 插入列名
```

[bash - How can I convert tabs to spaces in every file of a directory? - Stack Overflow](https://stackoverflow.com/questions/11094383/how-can-i-convert-tabs-to-spaces-in-every-file-of-a-directory)


find 的一种高级命令方式

```
find . -name '*.txt' ! -type d -exec bash -c 'expand -t 4 "$0" > /tmp/e && mv /tmp/e "$0"' {} \;
```

替换 tab 为4个 空格


### ag 搜索和替换

```
ag -0 -l "ignoreWrongs" | xargs -0 sed -i -e "s/ignoreWrongs/ignoreDescriptions/g"
```


### 杀死进程

ps 查看进程

```
ps -ef
```

```
netstat -vanp tcp | grep 11200
fuser 8080/tcp
fuser -k 8080/tcp
```

### 查看文件读取编码

```
stat --format '%a' filename
```

### 查找符号链接并删除

```
find -type l -delete
```

### 查询 unique

```
csvsql --query 'select Speech  from 'top1000' group by Speech' top1000.csv
```

### 打印所有


### 音频切分

```
eyeD3 --remove-all * && \
eyeD3 -a "Ann Cook" * && \
eyeD3 -A "AAT_${PWD##*/}" * && \
eyeD3 --add-image=../../ESLImages/IQA_image.jpg:ARTIST * && 
for f in *.mp3; do eyeD3 -t "${f%.mp3}" "$f"; done
```

### 批量转换至 MP3

```
for f in *.aiff; do ffmpeg -i "$f" "${f%.aiff}.flac" -b:a 320k "${f%.aiff}.mp3"; done
```

### 批量打印时间

```
for i in *mp4;
do
    echo $i
    ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1:nokey=1 -sexagesimal $i
done
```


### merge  视频

```
ffmpeg -safe 0 -f concat -i mylist.txt -c copy sharing.mov
```

[h.264 - Concatenate two mp4 files using ffmpeg - Stack Overflow](http://stackoverflow.com/questions/7333232/concatenate-two-mp4-files-using-ffmpeg)


### 转换视频格式

```
ffmpeg -i input.flv -an -c:v copy output.m4v
```

### 查找含有某些内容的文件。


http://stackoverflow.com/questions/16956810/how-to-find-all-files-containing-specific-text-on-linux

###

```
/volume1/@docker/volumes/gogs-data/_data/gogs/conf/app.ini
```

在上方文件，修改docker的gogs配置

## vim

管理员权限保存文件

```
:w !sudo tee % 
```

关于安装

Debian 首先检查 /etc/apt/sources.list，`sudo apt-get update && sudo apt-get upgrade`, 然后安装 vim-nox 支持 python.



## 下载字幕

```
youtube-dl --list-subs url 
youtube-dl --all-subs --skip-download url  # 默认下载英语
```
添加字幕到 MP4
```
ffmpeg -i infile.mp4 -i infile.srt -c copy -c:s mov_text outfile.mp4
```

## 添加用户

## 安装字体

```
fc-cache -fv
```

```
fc-list
```

matplotlib 设置

```
[f.name for f in matplotlib.font_manager.fontManager.ttflist]
```


### sqlite 数据库操控

```
.mode csv 
-- use '.separator SOME_STRING' for something other than a comma.
.headers on 
.out file.dmp 
select * from MyTable;
```

参考这里 

* [Export SQLite Database To a CSV File](http://www.sqlitetutorial.net/sqlite-export-csv/)
* [database - Convert SQLITE SQL dump file to POSTGRESQL - Stack Overflow](http://stackoverflow.com/questions/4581727/convert-sqlite-sql-dump-file-to-postgresql)


### awk

awk 添加一列到文件夹里面

```
awk '{print $0","FILENAME}' * > tst.txt
```

## 密码管理

```
gpg --gen-key
sudo apt-get install rng-tools
```
