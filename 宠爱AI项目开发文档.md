***
1.数据库连接说明
  IP地址：123.206.53.143
  端口：3306
  用户名：root
  密码：******
  库名：pet

2.数据库设计
  1）用户登录相关表：
       member表：存储用户基本信息如昵称，电话，地址，头像等。
CREATE TABLE `member` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `nick_name` varchar(50) NOT NULL COMMENT '昵称',
  `real_name` varchar(100) DEFAULT NULL COMMENT '真实姓名',
  `avatar` varchar(150) DEFAULT NULL COMMENT '用户头像',
  `self_intro` varchar(250) DEFAULT NULL COMMENT '个性说明',
  `address` varchar(150) DEFAULT NULL COMMENT '地址',
  `sex` tinyint(2) DEFAULT NULL COMMENT '性别0男，1女',
  `email` varchar(100) DEFAULT NULL COMMENT '邮箱',
  `mobile` varchar(100) DEFAULT NULL COMMENT '手机号',
  `status` tinyint(4) DEFAULT NULL COMMENT '状态  0：禁用   1：正常',
  `create_user_id` bigint(20) DEFAULT NULL COMMENT '创建者ID',
  `create_time` datetime DEFAULT NULL COMMENT '创建时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `username` (`nick_name`)
) 


      member_auths表：关联member表，保存用户的登录方式（微信或手机号等），登录密码（身份凭证），token。

