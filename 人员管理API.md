#### 人员档案管理

```java
public class PersonnelFile{ 
    private string key;         //web端用listview检索，对于安卓端无实际意义。
    private String name;	    //名称
    private String department;	//部门
    private String position;    //职位
    private String id;          //档案编号
    private String location;    //档案位置
    private String fileImage;   //档案扫描件（图片在服务器的位置）
}
//供参考，需要5个API(第一个请求是get,后面全是post)
获取全部人员信息：peoplemanagement/PersonnelFile/getAll    //前端：。后端返回：JSON数组
获取特定人员的扫描件：peoplemanagement/PersonnelFile/getPicture //前端：
添加人员的个人信息：peoplemanagement/PersonnelFile/addJson    //添加PersonnelFile信息
添加人员的图片：peoplemanagement/PersonnelFile/addPicture  //添加对应的图片
删除指定人员：peoplemanagement/PersonnelFile/delete    //删除（同时删除信息和图片)
修改指定人员：peoplemanagement/PersonnelFile/modified  //修改（针对修改基础信息，图片暂定不可修改）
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
```

#### 岗位资质和授权 

```java
public class PostManage{
    private String name;          //被授权人姓名
    private String gender;        //性别                          
    private String title;         //职称
    private String degree;        //文化程度
    private String major          //毕业专业
    private String graduationTime //毕业时间
    private String department;    //所属部门
    private String position;      //拟任岗位
    private String comfirmPerson; //确认人
    private String comfirmDate;   //确认日期
}
```

#### 离任人员管理 

```java
public class ResigningStaff{
    private String name;          //姓名
    private String gender;        //性别                          
    private String title;         //职称
    private String degree;        //文化程度
    private String major          //所学专业
    private String Department;    //所在部门
    private String position;      //岗位
    private String resignDate;    //离任日期
}
```

