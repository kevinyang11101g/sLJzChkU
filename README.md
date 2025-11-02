## 前言

医患管理系统是一个致力于提高医疗服务质量、方便医患沟通的平台。本项目基于SSM（Spring、Spring MVC、MyBatis）框架，结合前端技术Vue、JS和CSS3，实现了一套功能完善的医患管理系统。以下是本项目的详细介绍。

## 内容介绍

本项目主要实现了以下功能：

1. 医生管理：包括医生信息的添加、修改、查询和删除。
2. 病患管理：包括病患信息的添加、修改、查询和删除。
3. 挂号管理：实现病患在线挂号，预约医生。
4. 药品管理：包括药品信息的添加、修改、查询和删除。
5. 病历管理：记录病患的病历信息，方便医生查阅。
6. 费用管理：实现病患费用的查询和结算。

通过这些功能，医患管理系统可以有效提高医疗服务的效率，降低医患之间的沟通成本。

## 技术介绍

- 语言：Java
- 使用框架：Spring、Spring MVC、MyBatis
- 前端技术：JS、Vue、CSS3
- 开发工具：IDEA/Eclipse
- 数据库：MySQL 5.7/8.0
- 数据库管理工具：phpstudy/Navicat
- JDK版本：jdk1.8
- Maven：apache-maven 3.8.1-bin
- 前端环境：Node.Js 12\14\16

## 核心代码

以下是医患管理系统中一个简单的查询病患信息的核心代码：

```java
// 在PatientMapper.xml中定义SQL语句
<select id="selectPatients" resultType="Patient">
    SELECT * FROM patient WHERE name LIKE #{name}
</select>

// 在PatientService.java中定义查询方法
public List<Patient> selectPatients(String name) {
    return patientMapper.selectPatients(name);
}

// 在PatientController.java中处理请求
@RequestMapping(value = "/searchPatients", method = RequestMethod.GET)
public String searchPatients(String name, Model model) {
    List<Patient> patients = patientService.selectPatients(name);
    model.addAttribute("patients", patients);
    return "patientList";
}
```

## 免费源码获取

```
5000套系统成品在线演示视频，复制到流浪器： 
```
```
https://www.yuque.com/yuqueyonghux32e1j/kxdc9g/ad8oz3bamkxmay0e#Cxun
```
![下载](https://img12.360buyimg.com/ddimg/jfs/t1/339687/11/1349/28408/68ad865fF412d7877/adaa650483a100f2.jpg)

## 项目截图

![封面图片](https://img12.360buyimg.com/ddimg/jfs/t1/332204/17/4164/140115/68acb408F8a1348b8/25da4000b9b877d2.jpg)

![介绍图片](https://img10.360buyimg.com/ddimg/jfs/t1/332008/34/4211/54542/68acb3e1F7d8699dc/08363e07884c79d5.jpg)

![介绍图片](https://img13.360buyimg.com/ddimg/jfs/t1/330403/36/4210/80948/68acb3e1Fe763324e/a411f12db882eb15.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/332990/31/4075/38880/68acb3e1F2a2c4a02/55fa949f38b6a411.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/287748/25/26770/36282/68acb3e2Fb0593e8e/3ea63a4e2ba13f7d.jpg)

![介绍图片](https://img13.360buyimg.com/ddimg/jfs/t1/324424/15/10743/60473/68acb3e3Ffa8a007c/cccfd4bc389af07e.jpg)

![介绍图片](https://img13.360buyimg.com/ddimg/jfs/t1/301587/17/21606/41413/68acb3e3F6393a32e/905b314b81cd2672.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/332665/28/4208/39505/68acb3e4Fd8602d60/d17876c3101cd2ab.jpg)

![介绍图片](https://img12.360buyimg.com/ddimg/jfs/t1/334133/17/4306/58226/68acb3e5F575fb5b2/34dbfd4ebb48a16e.jpg)

![介绍图片](https://img13.360buyimg.com/ddimg/jfs/t1/330654/17/4055/79004/68acb3e6Fe926d22d/4d969a14ddb6eadf.jpg)

