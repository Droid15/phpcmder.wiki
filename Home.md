Welcome to the phpcmder wiki!

1>> phpcmder是一个简洁的php-cli客户端，提供最基本的php命令行交互。你可以像使用Chrome Console或者Python cli那样使用php命令，旨在让学习或者开发人员更便利地学习和调试php代码。

1 >> phpcmder is a simple PHP client that provides the most basic PHP command line interaction. You can use the PHP command like using Chrome Console or Python Cli to make learning or developers learn and debug PHP code more conveniently.

2>> 脚本主体是cmder.php，本质上只是个php文件所以依赖php环境，事先需要安装php环境确认执行php -v是有响应的。因为命令行交互要实时运行终端输入的字符并且需要记录一些上下文关系，脚本依赖php自带的系统函数eval()。

2 >> The main body of the script is cmder.php, which is essentially just a PHP file, so it depends on the PHP environment. It is necessary to install the PHP environment in advance to confirm that the execution of php -v has a response. Because the command line interacts to run the character input in the terminal in real time and needs to record some contextual relationships, the script depends on the system function eval() that comes with PHP.

3>> cmder.php脚本目前还停留在v0.1版本并不完善，只是勉强可以使用。目前脚本支持tab键提示内置函数，支持记录当前会话声明的变量，当然也支持include和require这种外部脚本文件引入，这使得调试composer扩展包变得可能。但目前脚本还不能很好地处理致命异常，在执行中遇到致命异常脚本会强制退出，且脚本目前并不支持记录上一次打开终端时执行的代码，也不支持回车键换行操作。希望后续我有工作外的时间将脚本持续完善，祝你使用愉快！

3 >> cmder.php script is still not perfect in V0.1 version, but it can be barely used. At present, the script supports the TAB key prompts the built -in function, which supports the variables of the current session statement. Of course, it also supports the introduction of external script files such as Include and Require, which makes the debugging composer extension possible. However, at present, the script cannot be handled well. In the execution, the fatal abnormal script will be forced to exit. At present, the script does not support the code executed when the terminal is opened in the last time. I hope that I will continue to improve the script time outside the job, and I wish you a happy use!