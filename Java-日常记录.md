# 作为我的读书笔记:)
## 1. 便于以后查看。2. 可以随时更改。

java编程思想和Java核心感觉不容易学，也没办法知道自己学到什么程度，对新手不友好还是过段时间打好基础再看。
明天看看java程序设计基础，感受如何。

10/21/2017
1.数值类型转换
  如果运算对象之一是double，就将另一个转换为double。
  否则：float，long，int。
如：1/2=0；1.0/2=0.5

double f =4.5；
int i=(int)f;//i的数值是4.5.

System.out.print("He said /"Java is fun/"");//输出 He said "Java is fun"

char能表示字符，string则表示字符串。

如何声明string的变量和如何将字符串赋值给变量以及如何连接字符串。
String message="welcome"+"to java";  //message=welcome to java.
message+="and java is fun";//message welcome to java and java is fun.

### 22/10/2017
  从输入对话框获取输入：
  `import javax.swing.JOptionPans;`
  `String output="";`
  `JOptionPane.showMessageDialog(null,output);`
  从控制台获取输入：
  `import java.util.scanner;`
  `Scanner scanner=new Scanner(System.in);`
  `double b=scanner.nextDouble();
## 10/23/2017
   java.swing.JOptionPane;、\\引入JOptionPane
   String string=JOptionPane.showInputDialog("Message");\\创建对话框，返回string；
   double double=Double.parseDouble(string);\\string转化换数据类型；
   string string=Message;\\数据类型转换string;
   JOptionPane.showMessageDialog(string);  \\在窗口显示string；

  
 ## 10/27/2017
  print(a<b? ""+num:"  "+num);
  System.exit(0); //退出程序。
  System.out.println();//调用光标移到下一行；
  continue；break；
  








