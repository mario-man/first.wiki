# joinbe migration

### 配置文件
`修改common/config/main-local.php 中数据库账号密码等信息`

### 创建数据库
``` 
mysql> create database db_common;
mysql> create database db_jap_100;
mysql> create database db_crm_100;
mysql> create database db_webpos_100;
```

### 初始化数据库表结构
``` 
erp> ./yii joinbe/migrate  company_id=100 platform=common
erp> ./yii joinbe/migrate  company_id=100 platform=jap
erp> ./yii joinbe/migrate  company_id=100 platform=crm
erp> ./yii joinbe/migrate  company_id=100 platform=webpos
```

#### 初始化客户公司信息
```sql 
mysql>  use db_common;
mysql>  insert into company(id, name) values(100,"上海琢本网络");
```


### 我很懒
``` 
erp> ./yii joinbe-migrate.sh
```

### [二次开发]创建数据库变更文件 `非安装必选`
```  形如：
erp> ./yii joinbe/migrate/create alter_rename_name_to_title  company_id=100 platform=jap
```
` 默认文件创建在 common/modules/console/migration/migrations/jap`
其他 crm 类似
