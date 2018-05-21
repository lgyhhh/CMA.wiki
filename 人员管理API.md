## 1.人员档案管理

简要描述：对内部人员电子及实体档案进行增删改查等管理。

|接口名称|StaffFile                              |
|请求地址|http://119.23.38.100:8080/cma/StaffFile|
|请求协议|http                                   |

### 1.1 getAll 方法

 * 1.1.1 接口说明

| 接口描述 | 获取全部人员信息 |
| 接口地址 | /getAll |
| 请求方式 | GET |

* 1.1.2 请求参数 
无

* 1.1.3 响应参数

| 参数名称 | 参数类型 | 描述 |
| ------- | ------- | ----- |
| code | String | 返回状态码(200成功， 404错误) | 

```java
public class StaffFile{ 
    private string key;         //web端用listview检索，对于安卓端无实际意义。
    private String name;	//名称
    private String department;	//部门
    private String position;    //职位
    private String fileId;          //档案编号
    private String location;    //档案位置
    private String fileImage;   //档案扫描件（图片在服务器的位置）
}

获取全部人员信息：/StaffFile/getAll    
	//GET
	//前端：无
	//后端返回：JSON数组[{},{},...]，带图片
获取全部人员信息（FILE=NULL）：/StaffFile/getAllwithoutpics    
	//GET
	//前端：无
	//后端返回：JSON数组[{},{},...]，不带图片
获取特定人员的扫描件：/StaffFile/getPicture 
	//GET
	//前端：人员姓名，{name:"xxxx"}。
	//后端返回：所有同名的人员的扫描件，JSON数组，[{fileImage:xxx},{},...]
添加人员的个人信息：/StaffFile/addStaff   
	//POST
	//前端：一个完整的PersonalFile{key:xxx,name:xxx,...,fileImage:xxx}
	//后端：需要判断file是否为空，添加成功返回字符串"ok"
添加人员的图片：/StaffFile/addPicture  
	//POST
	//前端：{name:xxx,fileImage:xxx}，
	//后端：返回"ok"
删除指定人员：/StaffFile/delete    
	//POST
	//前端：{name:xxx}
	//后端：删除所有名字为xxx的人，返回"ok"
修改指定人员：/StaffFile/modify  //修改（针对修改基础信息，图片暂定不可修改）
	//POST
	//前端：JSON数组，[{name:xxx},{StaffFile对象}]
	//后端：返回"ok"
查询指定人员：/StaffFile/querybyname?name=xxx
	//GET
	//前端：名字写在url里了
	//后端：返回所有名为xxx的人，[{},{},...]，带图片！
```

#### 人员培训管理

```java
public class StaffTraining{
    private String name;     //培训名称
    private String time;     //培训时间
    private String location; //培训地点
    private String speaker;  //主讲人
    private String content;  //培训内容
    private String remarks;  //备注
}

获取全部的人员培训信息：/StaffTraining/getAll
	//GET
	//前端：无
	//后端返回：JSON数组[{},......,{}]

添加人员培训信息：/StaffTraining/addStaff
	//POST
	//前端：PersonnelTraining的对象信息，包括{name:xxx,......,remarks:xxx}
	//后端：判断被添加对象的成员信息name、time、location、speaker和content全部不为空，然后扫描已有的全部培训信息避免重复添加

修改人员培训信息：/StaffTraining/modify
	//POST
	//前端：JSON数组[{name:xxx},{StaffTraining Object}]
	//后端：按name检索出匹配的对象，返回修改成功与否的提示信息

查询人员培训信息：/StaffTraining/querybyname?name=xxx
	//GET
	//前端：名字包含在url中
	//后端：返回所有培训名称匹配的培训信息对象数组，[{},......,{}]

删除人员培训信息：/StaffTraining/delete
	//POST
	//前端：{name:xxx}
	//后端：删除name为xxx的人员培训信息，返回删除成功与否的提示信息

```

#### 人员考核管理

```java
public class StaffTesting{
    private String name;     //考核名称
    private String time;     //考核时间
    private String content;  //考核内容
    private String result;   //考核结果
    private String person;   //负责人
    private String auditor;  //审核人
    private String auditTime;//审核时间 
}

获取全部人员考核信息：/StaffTesting/getAll
        //GET
        //前端：无
        //后端返回：JSON数组[{},{},...]

添加人员考核信息：/StaffTesting/addStaff
        //POST
        //前端：一个完整的StaffTesting{name:xxx,time:xxx,...,auditTime:xxx}
        //后端：需要判断file是否为空，添加成功返回字符串“ok”

删除指定人员考核信息：/StaffTesting/delete
        //POST
        //前端：{name:xxx}
        //后端：删除名字为“xxx”的人员考核信息，返回“ok”

修改指定人员考核信息：/StaffTesting/modify
        //POST
        //前端：JSON数组[{name:xxx},{StaffTesting对象}]
        //后端：返回“ok”

查询指定人员考核信息：/StaffTesting/querybyname?name=xxx
        //GET
        //前端：名字包含在url里
        //后端：返回考核名称为“xxx”的人员考核信息，[{},{},...,{}]

```

#### 岗位资质和授权 

```java
public class StaffAppointment{
    private String name;          //被授权人姓名
    private String title;         //职称
    private String degree;        //文化程度
    private String major          //毕业专业
    private String graduationTime //毕业时间
    private String department;    //所属部门
    private String position;      //拟任岗位
    private String comfirmPerson; //确认人
    private String comfirmDate;   //确认日期
}

获取所有被授权人信息：/StaffAppointment/getAll
    //GET
    //前端：无
    //后端返回：JSON数组[{},{},...]
添加被授权人信息：/StaffAppointment/addStaff
    //POST
    //前端：一个完整的PostManage{name:xxx,title:xxx...comfirmDate:xxx}
    //后端：需要判断file是否为空，添加成功返回字符串"ok"
删除指定被授权人：/StaffAppointment/delete
    //POST
    //前端：{name:xxx}
    //后端：删除所有名字为xxx的人，返回"ok"
修改指定被授权人：/StaffAppointment/modify
    //POST
    //前端：JSON数组，[{name:xxx},{StaffAppointment对象}]
    //后端：返回"ok"
查询指定被授权人：/StaffAppointment/querybyname?name=xxx
    //GET
    //前端：名字写在url里了
    //后端：返回所有名为xxx的人,[{},{},...]
```

#### 离任人员管理 

```java
public class StaffResigning {
    private String name;          //姓名                      
    private String title;         //职称
    private String degree;        //文化程度
    private String major          //所学专业
    private String department;    //所在部门
    private String position;      //岗位
    private String resignDate;    //离任日期
}

获取所有离任人员信息：/StaffResigning/getAll
    //GET
    //前端：无
    //后端返回：JSON数组[{},{},...]
添加离任人员信息：/StaffResigning/addJson
    //POST
    //前端：一个完整的PostManage{name:xxx,title:xxx...resignDate:xxx}
    //后端：需要判断file是否为空，添加成功返回字符串"ok"
删除指定离任人员：/StaffResigning/delete
    //POST
    //前端：{name:xxx}
    //后端：删除所有名字为xxx的人，返回"ok"
修改指定离任人员：/StaffResigning/modified
    //POST
    //前端：JSON数组，[{name:xxx},{StaffResigning对象}]
    //后端：返回"ok"
查询指定离任人员：/StaffResigning/querybyname?name=xxx
    //GET
    //前端：名字写在url里了
    //后端：返回所有名为xxx的人
```

