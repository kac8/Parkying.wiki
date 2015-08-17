## 数据字典

<br/>
### 管理员 pky_admin
<hr/>

    -- ----------------------------
    -- Table structure for pky_admin
    -- ----------------------------
    DROP TABLE IF EXISTS `pky_admin`;
    CREATE TABLE `pky_admin` (
      `id` smallint(5) unsigned NOT NULL AUTO_INCREMENT COMMENT '信息id',
      `username` varchar(30) NOT NULL COMMENT '用户名',
      `password` char(32) NOT NULL COMMENT '密码',
      `nickname` char(32) NOT NULL COMMENT '昵称',
      `question` tinyint(1) unsigned NOT NULL COMMENT '登录提问',
      `answer` varchar(50) NOT NULL COMMENT '登录回答',
      `levelname` tinyint(1) unsigned NOT NULL COMMENT '级别',
      `checkadmin` enum('true','false') NOT NULL COMMENT '审核',
      `loginip` char(20) NOT NULL COMMENT '登录IP',
      `logintime` int(10) unsigned NOT NULL COMMENT '登录时间',
      PRIMARY KEY (`id`)
    ) ENGINE=MyISAM AUTO_INCREMENT=2 DEFAULT CHARSET=utf8;