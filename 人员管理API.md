#### 人员档案管理

```java
public class PersonnelFile{ 
    private string key;         //web端用listview检索，对于安卓端无实际意义。
    private String name;	    //名称
    private String department;	//部门
    private String position;    //职位
    private String id;          //档案编号
    private String location;    //档案位置
    private FILE fileImage;   //档案扫描件（图片在服务器的位置）
}

获取全部人员信息：peoplemanagement/PersonnelFile/getAll    
	//GET
	//前端：无
	//后端返回：JSON数组[{},{},...]，带图片
获取全部人员信息（FILE=NULL）：peoplemanagement/PersonnelFile/getAllwithoutpics    
	//GET
	//前端：无
	//后端返回：JSON数组[{},{},...]，不带图片
获取特定人员的扫描件：peoplemanagement/PersonnelFile/getPicture 
	//GET
	//前端：人员姓名，{name:"xxxx"}。
	//后端返回：所有同名的人员的扫描件，JSON数组，[{fileImage:xxx},{},...]
添加人员的个人信息：peoplemanagement/PersonnelFile/addJson    
	//POST
	//前端：一个完整的PersonalFile{key:xxx,name:xxx,...,fileImage:xxx}
	//后端：需要判断file是否为空，添加成功返回字符串"ok"
添加人员的图片：peoplemanagement/PersonnelFile/addPicture  
	//POST
	//前端：{name:xxx,fileImage:xxx}，
	//后端：返回"ok"
删除指定人员：peoplemanagement/PersonnelFile/delete    
	//POST
	//前端：{name:xxx}
	//后端：删除所有名字为xxx的人，返回"ok"
修改指定人员：peoplemanagement/PersonnelFile/modified  //修改（针对修改基础信息，图片暂定不可修改）
	//POST
	//前端：JSON数组，[{name:xxx},{personnelfile对象}]
	//后端：返回"ok"
查询指定人员：peoplemanagement/PersonnelFile/querybyname?name=xxx
	//GET
	//前端：名字写在url里了
	//后端：返回所有名为xxx的人，[{},{},...]，带图片！
```

#### 人员培训管理

```java
public class PersonnelTraining{
    private String name;     //培训名称
    private String time;     //培训时间
    private String location; //培训地点
    private String speaker;  //主讲人
    private String content;  //培训内容
    private String remarks;  //备注
}

获取全部的人员培训信息：peoplemanagement/PersonnelTraining/getAll
	//GET
	//前端：无
	//后端返回：JSON数组[{},......,{}]

添加人员培训信息：peoplemanagement/PersonnelTraining/addJson
	//POST
	//前端：PersonnelTraining的对象信息，包括{name:xxx,......,remarks:xxx}
	//后端：判断被添加对象的成员信息name、time、location、speaker和content全部不为空，然后扫描已有的全部培训信息避免重复添加

修改人员培训信息：peoplemanagement/PersonnelTraining/modify
	//POST
	//前端：JSON数组[{name:xxx},{PersonnelTraining Object}]
	//后端：按name检索出匹配的对象，返回修改成功与否的提示信息

查询人员培训信息：peoplemanagement/PersonnelTraining/querybyname?name=xxx
	//GET
	//前端：名字包含在url中
	//后端：返回所有培训名称匹配的培训信息对象数组，[{},......,{}]

删除人员培训信息：peoplemanagement/PersonnelTraining/delete
	//POST
	//前端：{name:xxx,time:xxx,location:xxx,speaker:xxx,content:xxx}
	//后端：删除与前端信息完全匹配的对象，返回删除成功与否的提示信息

```

#### 人员考核管理

```java
public class PersonnelTesting{
    private String name;     //考核名称
    private String time;     //考核时间
    private String content;  //考核内容
    private String result;   //考核结果
    private String person;   //负责人
    private String auditor;  //审核人
    private String auditTime;//审核时间 
}

获取全部人员考核信息：peoplemanagement/PersonnelTesting/getAll
        //GET
        //前端：无
        //后端返回：JSON数组[{},{},...]

添加人员考核信息：peoplemanagement/PersonnelTesting/addJson
        //POST
        //前端：一个完整的PersonnelTesting{name:xxx,time:xxx,...,auditTime:xxx}
        //后端：需要判断file是否为空，添加成功返回字符串“ok”

删除指定人员考核信息：peoplemanagement/PersonnelTesting/delete
        //POST
        //前端：{name:xxx}
        //后端：删除名字为“xxx”的人员考核信息，返回“ok”

修改指定人员考核信息：peoplemanagement/PersonnelTesting/modified
        //POST
        //前端：JSON数组[{name:xxx},{personneltesting对象}]
        //后端：返回“ok”

查询指定人员考核信息：peoplemanagement/PersonnelTesting/querybyname?name=xxx
        //GET
        //前端：名字包含在url里
        //后端：返回考核名称为“xxx”的人员考核信息，[{},{},...,{}]

```

#### 岗位资质和授权 

```java
public class PostManage{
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

获取所有被授权人信息：peoplemanagement/PostManage/getAll
    //GET
    //前端：无
    //后端返回：JSON数组[{},{},...]
添加被授权人信息：peoplemanagement/PostManage/addJson
    //POST
    //前端：一个完整的PostManage{name:xxx,title:xxx...comfirmDate:xxx}
    //后端：需要判断file是否为空，添加成功返回字符串"ok"
删除指定被授权人：peoplemanagement/PostManage/delete
    //POST
    //前端：{name:xxx}
    //后端：删除所有名字为xxx的人，返回"ok"
修改指定被授权人：peoplemanagement/PostManage/modified
    //POST
    //前端：JSON数组，[{name:xxx},{PostManage对象}]
    //后端：返回"ok"
查询指定被授权人：peoplemanagement/PostManage/querybyname?name=xxx
    //GET
    //前端：名字写在url里了
    //后端：返回所有名为xxx的人,[{},{},...]
```

#### 离任人员管理 

```java
public class ResigningStaff{
    private String name;          //姓名                      
    private String title;         //职称
    private String degree;        //文化程度
    private String major          //所学专业
    private String Department;    //所在部门
    private String position;      //岗位
    private String resignDate;    //离任日期
}

获取所有离任人员信息：peoplemanagement/ResigningStaff/getAll
    //GET
    //前端：无
    //后端返回：JSON数组[{},{},...]
添加离任人员信息：peoplemanagement/ResigningStaff/addJson
    //POST
    //前端：一个完整的PostManage{name:xxx,title:xxx...resignDate:xxx}
    //后端：需要判断file是否为空，添加成功返回字符串"ok"
删除指定离任人员：peoplemanagement/ResigningStaff/delete
    //POST
    //前端：{name:xxx}
    //后端：删除所有名字为xxx的人，返回"ok"
修改指定离任人员：peoplemanagement/ResigningStaff/modified
    //POST
    //前端：JSON数组，[{name:xxx},{ResigningStaff对象}]
    //后端：返回"ok"
查询指定离任人员：peoplemanagement/ResigningStaff/querybyname?name=xxx
    //GET
    //前端：名字写在url里了
    //后端：返回所有名为xxx的人
```

