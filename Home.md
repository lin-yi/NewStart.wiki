

**函数**

网关列表发生变化

**函数声明**
```
- (void)gatewayListChanged:(BOOL)add gateway:(TJGatewayModel *)gateway gatewayList:(NSArray<TJGatewayModel *> *)gatewayList;
```

**参数**


|参数名|描述|
| --- | --- |
| add | ture | : 添加了新网关 false : 删除了网关|
| gateway | 网关 |
| gatewayList | 网关列表 |


---
**函数**

切换当前网关

**函数声明**
```
- (void)currentGateWayChanged:(TJGatewayModel *)currentGateway 
			      originalGateway:(TJGatewayModel *)originalGateway;
```
**参数**

|   参数名   |  描述   |
| --- | --- |
| currentGateway | 当前网关 |
| originalGateway | 切换前的网关 |


---
**函数**

添加网关结果通知

**函数声明**
```
- (void)addGatewayResultNotify:(TJAddGatewayResult)result;
```
**参数**

|   参数名   |  描述   |
| --- | --- |
| result | 添加网关结果 |


---
**函数**

网关在线状态发生改变

**函数声明**
```
- (void)gatewayOnlineStateChanges:(NSArray<TJGatewayModel *> *)changes;
```
**参数**

|   参数名   |  描述   |
| --- | --- |
| changes | 在线状态发生改变的网关 |

---
**函数**

网关信息更新

**函数声明**
``````
- (void)gatewayInfoDidUpdate:(TJGatewayModel *)gateway;
```
**参数**

|   参数名   |  描述   |
| --- | --- |
| gateway | 网关 |

---
**函数**

网关列表
**属性声明**
```
@property (nonatomic,strong,readonly) NSArray<TJGatewayModel *> *gatewayList;
```

---
**函数**

当前网关id
**属性声明**
```
@property (nonatomic,copy,readonly) NSString *currentGatewayId;
```


---
**函数**

当前网关
**属性声明**
```
@property (nonatomic,strong,readonly) TJGatewayModel *currentGateway;
```

---
**函数**

单例 Singleton

**函数声明**
```
+ (instancetype)shareInstance;
```

---
**函数**

添加网关代理

**函数声明**
```
- (void)addGatewayDelegate:(id<TJGatewayDelegate>)delegate;
```

**参数**

---
**函数**

获取网关列表

**函数声明**
```
- (void)getGatewayList:(void(^)(NSArray<TJGatewayModel *> * gatewayList))complete;
```

**参数**

---
**函数**

获取【局域网】网关列表

**函数声明**
```
- (void)getLanGatewayList:(void(^)(NSArray<TJGatewayModel *> * gatewayList))complete;
```

**参数**

---
**函数**

根据网关id查询网关

**函数声明**
```
- (TJGatewayModel * __nullable)getGatewayById:(NSString *)gatewayId;
```
**参数**

|   参数名   |  描述   |
| --- | --- |
| gatewayId | 网关id |


---
**函数**

设置当前网关

**函数声明**
```
- (void)setCurrentGateway:(NSString *)gatewayId complete:(void(^ __nullable)(void))complete;
```
**参数**

|   参数名   |  描述   |
| --- | --- |
| gatewayId | 网关id |

---
**函数**

添加网关


**函数声明**
```
- (void)addGateway:(NSString *)gatewayId
	         password:(NSString *)password
completeWithError:(void(^ __nullable)(NSError * error))complete;
```
**参数**

|   参数名   |  描述   |
| --- | --- |
| gatewayId | 网关id |
| password | 网关密码 |
| complete | 添加网关请求发送完成回调 (值带表发送添加网关请求发送完成，不代表网关添加成功或失败）|


---
**函数**

删除网关

**函数声明**
```
- (void)deleteGateway:(NSString *)gatewayId
      completeWithError:(void(^ __nullable)(NSError * error))complete;
```
**参数**

|   参数名   |  描述   |
| --- | --- |
| gatewayId | 网关id |
| complete | 删除网关回调 |



---
**函数**

允许设备连接网关


**函数声明**
```
- (void)enableDeviceConnect:(void(^ __nullable)(NSInteger timeInterval))success
                   failure:(void(^ __nullable)(NSError * error))failure;
```
**参数**

|   参数名   |  描述   |
| --- | --- |
| success | 成功回调 |
| failure | 失败回调 |


---
**函数**

禁止设备连接网关


**函数声明**
```
- (void)disableDeviceConnect:(void(^ __nullable)(id response))success
                    failure:(void(^ __nullable)(NSError * error))failure;
```
**参数**

|   参数名   |  描述   |
| --- | --- |
| success | 成功回调 |
| failure | 失败回调 |


---
**函数**

获取网关信息


**函数声明**

```
- (void)getGatewayInformationByGatewayId:(NSString *)gatewayId
					                         success:(void(^ __nullable)(TJGatewayModel *gateway))success
						                     failure:(void(^ __nullable)(NSError * error))failure;
```
**参数**

|   参数名   |  描述   |
| --- | --- |
| gatewayId | 网关id
| success | 成功回调 |
| failure | 失败回调 |


---
**函数**

修改网关名称

**函数声明**
```
- (void)modifyGatewayName:(NSString *)name
            			    password:(NSString *)password
               			  success:(void(^ __nullable)(id response))success
               			   failure:(void(^ __nullable)(NSError * error))failure;
```
**参数**

|   参数名   |  描述   |
| --- | --- |
| name | 网关新名称
| password | 网关密码
| success | 成功回调 |
| failure | 失败回调 |


---
**函数**

修改网关密码


**函数声明**
```
- (void)modifyGatewayPassword:(NSString *)newPassword
                 oldPassword:(NSString *)oldPassword
                     success:(void(^ __nullable)(id response))success
                     failure:(void(^ __nullable)(NSError * error))failure;
```
**参数**

|   参数名   |  描述   |
| --- | --- |
| newPassword | 新网关密码
| oldPassword | 旧网关密码
| success | 成功回调 |
| failure | 失败回调 |



---
**函数**

重启网关

**函数声明**
```
- (void)gatewayReboot:(NSString *)password
             success:(void(^ __nullable)(id response))success
             failure:(void(^ __nullable)(NSError * error))failure;
```
**参数**

|   参数名   |  描述   |
| --- | --- |
| password | 网关密码
| success | 成功回调 |
| failure | 失败回调 |

---
**函数**

网关权限转移


**函数声明**
```
- (void)gatewayOwnerTransfer:(NSString *)password
                   newOwner:(NSString *)newOwner
                    success:(void(^ __nullable)(id response))success
                    failure:(void(^ __nullable)(NSError * error))failure;
```
**参数**

|   参数名   |  描述   |
| --- | --- |
| password | 网关密码
| newOwner | 接收者
| success | 成功回调 |
| failure | 失败回调 |

---
**函数**

APP备份网关数据文件


**函数声明**
```
- (void)gatewayBackup:(NSString *)password
             success:(void(^ __nullable)(id response))success
             failure:(void(^ __nullable)(NSError * error))failure;
```
**参数**

|   参数名   |  描述   |
| --- | --- |
| password | 网关密码 |
| success | 成功回调 |
| failure | 失败回调 |

---
**函数**

服务器用户备份数据恢复到网关


**函数声明**
```
- (void)gatewayBackupRecover:(NSString *)password
                  gatewayId:(NSString *)gatewayId
                    success:(void(^ __nullable)(id response))success
                    failure:(void(^ __nullable)(NSError * error))failure;
```
**参数**

|   参数名   |  描述   |
| --- | --- |
| password | 网关密码|
| gatewayId | 网关id |
| success | 成功回调 |
| failure | 失败回调 |

---
**函数**

升级网关


**函数声明**
```
- (void)gatewayUpgrade:(void(^ __nullable)(id response))success
              failure:(void(^ __nullable)(NSError * error))failure;
```
**参数**

|   参数名   |  描述   |
| --- | --- |
| success | 成功回调 |
| failure | 失败回调 |

---
**函数**

设置城市时区

**函数声明**
```
- (void)setGatewayTimeZone:(NSString *)cityCode
                 zoneCode:(NSString *)zoneCode
                  success:(void(^ __nullable)(id response))success
                  failure:(void(^ __nullable)(NSError * error))failure;
```
**参数**

|   参数名   |  描述   |
| --- | --- |
| cityCode | 城市代码 |
| zoneCode | 时区代码 |
| success | 成功回调 |
| failure | 失败回调 |
