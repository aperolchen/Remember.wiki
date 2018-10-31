在实际编程中，自己编写代码处理命令行参数是比较麻烦且容易出错的。一般我们会直接用getopt()和getopt_long()函数。
## getopt()用于处理“单字母”选项，如 -a, -t等
#include <unistd.h>  
int getopt(int argc, char *const argv[], const char *optstring);  
extern char *optarg;  
extern int opting, opterr, optopt;  

### optstring:
作为getopt()的第三个参数，用于规定合法选项(option)以及选项是否带有参数(argument)，一般为合法选项字母构成的字符串，如果字母后面带有冒号：，就说明该选项必须有参数。如“ht:”，说明有两个选项-h和-t，且后者-t必须带有参数(如-t 60)。  
### 返回值  
option character: 一般情况下，getopt()读取到合法选项，就返回该选项（一个字母）  
-1：结束标志
while ((opt = getopt(argc, argv, "ab:")) != -1) {...}  
?： 一般情况下，遇到非法参数或者参数缺失都会返回？。如果需要区分这两种错误，可以在optstring的开头加上:，如:ht:，这样参数缺失就会返回:，非法选项就返回？。  
:： 在optstring参数开头第一个字符为:时，遇到参数缺失返回:。