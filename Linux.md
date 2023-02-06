_Redhat官方文档：https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8_  
_GNU bash(shell)官方文档：https://www.gnu.org/software/bash/manual/bash.html_  

# 操作系统

## NetworkManager
_网络配置工具_

# shell编程

## 常用命令
### 特殊变量
$0 当前脚本的文件名  
$n 传递给脚本或函数的参数。n 是一个数字，表示第几个参数。例如，第一个参数是$1，第二个参数是$2。  
$# 传递给脚本或函数的参数个数。  
$* 传递给脚本或函数的所有参数。被双引号" "包含时，表示字符串。  
$@ 传递给脚本或函数的所有参数。被双引号" "包含时，表示数组。  
$? 上个命令的退出状态，或函数的返回值。一般情况下，大部分命令执行成功会返回 0，失败返回 1。  
$$ 当前Shell进程ID。对于 Shell 脚本，就是这些脚本所在的进程ID。
### shell运算
- let
```shell
let "s = $s + 1"
# 运算速度更快
```
- expr
```shell
s=`expr $s + 1`
```
### 输出重定向
shell中可能经常能看到：>/dev/null  2>&1。  
可以把这个组合：“>/dev/null  2>&1”分解为五部分。  
1：> 代表重定向到哪里，例如：echo "123" > /home/123.txt。  
2：/dev/null 代表空设备文件。/dev/null 相当于Windows的垃圾回收站，而且不需要你去手动清理。或者把它看成黑洞，只要把东西扔进去就没了  
3：2> 表示stderr标准错误。  
4：& 表示等同于的意思，2>&1表示2的输出重定向等同于1。（这里的1：指的是第一个>重定向的位置/dev/null）  
5：1 表示stdout标准输出，系统默认值是1，所以">/dev/null"等同于 "1>/dev/null"。  
因此，“>/dev/null 2>&1”也可以写成“1> /dev/null  2> &1”。而“&>/dev/null”，就是不管你是什么文件描述符，都重定向到/dev/null。  
语句执行过程为：  
1>/dev/null ：首先表示标准输出重定向到空设备文件，也就是不输出任何信息到终端，说白了就是不显示任何信息。  
2>&1 ：接着，标准错误输出重定向 到标准输出，因为之前标准输出已经重定向到了空设备文件，所以标准错误输出也重定向到空设备文件。  

### 判断语句
[ -a FILE ] 如果 FILE 存在则为真。

[ -b FILE ] 如果 FILE 存在且是一个块特殊文件则为真。

[ -c FILE ] 如果 FILE 存在且是一个字特殊文件则为真。

[ -d FILE ] 如果 FILE 存在且是一个目录则为真。

[ -e FILE ] 如果 FILE 存在则为真。

[ -f FILE ] 如果 FILE 存在且是一个普通文件则为真。

[ -g FILE ] 如果 FILE 存在且已经设置了SGID则为真。

[ -h FILE ] 如果 FILE 存在且是一个符号连接则为真。

[ -k FILE ] 如果 FILE 存在且已经设置了粘制位则为真。

[ -p FILE ] 如果 FILE 存在且是一个名字管道(F如果O)则为真。

[ -r FILE ] 如果 FILE 存在且是可读的则为真。

[ -s FILE ] 如果 FILE 存在且大小不为0则为真。

[ -t FD ] 如果文件描述符 FD 打开且指向一个终端则为真。

[ -u FILE ] 如果 FILE 存在且设置了SUID (set user ID)则为真。

[ -w FILE ] 如果 FILE 如果 FILE 存在且是可写的则为真。

[ -x FILE ] 如果 FILE 存在且是可执行的则为真。

[ -O FILE ] 如果 FILE 存在且属有效用户ID则为真。

[ -G FILE ] 如果 FILE 存在且属有效用户组则为真。

[ -L FILE ] 如果 FILE 存在且是一个符号连接则为真。

[ -N FILE ] 如果 FILE 存在 and has been mod如果ied since it was last read则为真。

[ -S FILE ] 如果 FILE 存在且是一个套接字则为真。

[ FILE1 -nt FILE2 ] 如果 FILE1 has been changed more recently than FILE2, or 如果 FILE1 exists and FILE2 does not则为真。

[ FILE1 -ot FILE2 ] 如果 FILE1 比 FILE2 要老, 或者 FILE2 存在且 FILE1 不存在则为真。

[ FILE1 -ef FILE2 ] 如果 FILE1 和 FILE2 指向相同的设备和节点号则为真。

[ -o OPTIONNAME ] 如果 shell选项 “OPTIONNAME” 开启则为真。

[ -z STRING ] “STRING” 的长度为零则为真。

[ -n STRING ] or [ STRING ] “STRING” 的长度为非零 non-zero则为真。

[ STRING1 == STRING2 ] 如果2个字符串相同。 “=” may be used instead of “==” for strict POSIX compliance则为真。

[ STRING1 != STRING2 ] 如果字符串不相等则为真。

[ STRING1 < STRING2 ] 如果 “STRING1” sorts before “STRING2” lexicographically in the current locale则为真。

[ STRING1 > STRING2 ] 如果 “STRING1” sorts after “STRING2” lexicographically in the current locale则为真。

[ ARG1 OP ARG2 ] “OP” is one of -eq, -ne, -lt, -le, -gt or -ge. These arithmetic binary operators return true if “ARG1” is equal to, not equal to, less than, less than or equal to, greater than, or greater than or equal to “ARG2”, respectively. “ARG1” and “ARG2” are integers.