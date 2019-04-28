#### 项目依赖
   - JDK1.8+
   - Maven
   - Git


#### 构建
```bash
    //使用https或者ssh从Github中将源代码clone到本地
    git clone git@github.com:zhishiquan/open-api-sdk.git
    
    //使用Maven构建项目并安装到本地仓库
    mvn clean install
```

#### 使用方式

```java
class OpenApiTest {
    /**
    * OpenApiClient 应该缓存起来便于下次使用 
    */
    private OpenApi openApi;
    
    @Before
    public void setUp() {
        this.openApi = OpenApi.builder()
                            .clientId("your client id")
                            .clientSecret("your client secret")
                            .isSandbox(true)
                            .build();    
    }
        
    /**
     * 创建训练营
     */
    @Test
    public void testAttendanceCreate() { 
        Long now = System.currentTimeMillis();
        AttendanceCreateResponse response = openApi.createAttendance(AttendanceCreate
            .builder()
            .name("JL测试创建训练营2")
            .creator("JL")
            .startTime(now)
            .endTime(now + 3600000L * 24L * 30L)
            .failDay(2)
            .money(200)
            .ratio(50)
            .mobile("13428888367")
            .build());
            System.out.println(JSON.toJSONString(response));
            Assert.assertEquals(0, response.getState().getCode());
        }
    
        /**
         * 隐藏训练营
         */
        @Test
        public void testHideCtrl() {
            AttendanceHideCtrlResponse response = openApi.attendanceHideCtrl(AttendanceHideCtrl
                    .builder()
                    .activityId("9cba96652cdb455d8bc7986783c69314")
                    .isHide(true)
                    .build());
            System.out.println(JSON.toJSONString(response));
            Assert.assertEquals(0, response.getState().getCode());
        }
}
```

#### 主要函数
```java
/**
 * create attendance function
 * params:
 *   AttendanceCreate
 *     - name  | 训练营名称
 *     - creator | 训练营发起人名称
 *     - startTime | 训练营开始时间
 *     - endTime | 训练营结束时间
 *     - money | 训练营报名价格 (报名费 + 奖金)
 *     - ratio | 训练营奖金比例 (money * ratio = 奖金金额,  剩下的就是给老师的报名费)
 *     - failDay | 允许失败天数
 *     - mobile | 老师的手机号码
 */
AttendanceCreateResponse createAttendance(AttendanceCreate attendanceCreate);

/**
 * create attendance function
 * params:
 *   AttendanceHideCtrl
 *     - activityId | 在[创建训练营接口中返回]
 *     - isHide | 是否隐藏 例子:true - 隐藏, false - 显示
 */
AttendanceHideCtrlResponse attendanceHideCtrl(AttendanceHideCtrl attendanceHideCtrl);
```

#### 注意事项
    - OpenApiClient的实例应该保存下来长期使用
