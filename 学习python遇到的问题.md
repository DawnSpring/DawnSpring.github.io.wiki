# 1、利用分片操作，实现一个 trim() 函数，该函数的功能是去除 字符串首尾 的所有空格，字符串中间的空格保留。如：' Hello World ' 处理成 'Hello World'。
https://web.shanbay.com/codetime/home/courses/burubg/chapters
上代码：
```
def trim(s):
  # 当第一个元素为空格
  #这里使用s[:1]而不是s[0]的原因是索引取值超出范围不会报错
  while s[:1] == ' ':
    s = s[1:]
  while s[-1:] == ' ':
    s = s[:-1]
  return s

print(trim(' Hello World'))
print(trim('Hello World '))
print(trim(' Hello World '))
print(trim('   Hello World   '))
print(trim(' '))
```
