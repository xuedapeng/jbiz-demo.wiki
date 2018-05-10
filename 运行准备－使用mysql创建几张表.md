* jbiz使用hibernate对关系数据库实现对象／关系映射（ORM），方便起见，demo采用轻量级mysql数据库。
* 创建表：

    * t_user 
    
    		id,	account, password, userId, apiKey, 
    		nickName, telephone, email, registerType, 
      		createTime, updateTime
      		
    * t_privilege
    
    		id, user_id, car_id, privilege, 
    		createTime, updateTime
      
    * t_car
    	
    		id, carNum, nickName, 
    		createTime, updateTime
    		
    * t_location(将来使用mongoDb)
    	
    		id, latitude, longitude, timestamp,
    		createTime, updateTime
    		
* 脚本
	
    		
