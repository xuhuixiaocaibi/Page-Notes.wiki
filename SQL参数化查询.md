一  以往的防御方式:
以前对付漏洞的方式主要有三种
1.字符串检测：限定内容只能由英文、数字等常规字符，如果检查到用户输入有特殊字符，直接拒绝。但缺点是，系统 中不可避免地会有些内容包含特殊字符，这时候总不能拒绝入库。
2.字符串替换：把危险字符替换成其他字符，缺点是危险字符可能有很多，一一枚举替换相当麻烦，也可能有漏网之 鱼。
3.存储过程：把参数传到存储过程进行处理，但并不是所有数据库都支持存储过程。如果存储过程中执行的命令也是通 过拼接字符串出来的，还是会有漏洞

二  那么什么是参数化查询
一个简单理解参数化查询的方式是把它看作只是一个T-SQL查询，它接受控制这个查询返回什么样的参数，通过使用不同的参数，一个参数化查询返回不同的结果，要获得一个参数化查询，你需要以一种特定的方式来编写你的代码，或它需要满足一组特定的标准。
有两种不同的方式来创建参数化查询，第一种是让查询优化器自动地参数化你的查询，另一种方式通过以一个特定方式来编写你的T-SQL代码，并将它传递给sp-executesql系统存储过程，从而编程一个参数化查询。

例一：参数化查询
参数化查询（parameterized Query或 Parameterized Statement）是访问数据库时，再需要填入数值或数据的地方，使用参数（parameter）来给值。

在使用参数化查询的情况下，数据库服务器不会将参数的内容视为SQL指令的一部分来处理，而是在数据库完成SQL指令的编译后，才套用参数运行，因此就算参数中含有指令，也不会被数据库运行，Access,  SQL SERVER ,  MySQL,等数据库都支持参数化查询。

//在ASP.NET程序中使用参数化查询

//ASO.NET环境下的查询化查询也是通过Connection对象和Command对象完成。如果数据库是SQL Server，就可以使用有名字的参数了，格式是“@”字符加上参数名。

SqlConnection conn=new SqlConnection("server=(local)\\SQL2008; user  id=sa; pwd=123456; initial  catalog=TestDb");
conn.Open();

SqlCommand  cmd=new SqlCommand("SELECT TOP 1 * FROM [ User ]  WHERE UserName=@UserName AND Pass+ word=@Passwrod");
cmd.Connection=conn;
cmd.Parameter.AddWithValue("UserName","user01");
cmd.Parameter.AddWithValue("Password","123456");

SqlDataReader  reader=cmd.ExecuteReader();
reader.Read();
int userId=reader.GetInt32(0);

reader.Close();
conn.Close();