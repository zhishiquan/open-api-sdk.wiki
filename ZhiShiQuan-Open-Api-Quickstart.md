#### Dependency
   - JDK1.8+
   - Maven
   - Git


#### Build
```bash
    // clone source code from github using ssh or https
    git clone git@github.com:zhishiquan/open-api-sdk.git
    
    // build the project and install it to your local maven repository
    mvn clean install
```

#### Usage

```java
class OpenApiTest {
    /**
    * open api client, 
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

#### Core Function Api
```java
/**
 * create attendance function
 * params:
 *   AttendanceCreate
 *     - name  | attendance name
 *     - creator | attendance creator
 *     - startTime | attendance startTime
 *     - endTime | attendance endTime
 *     - money | attendance price
 *     - ratio | return reward rate of your price where attendance finish
 *     - failDay | how many days miss where consider failure
 *     - mobile | teacher's mobile number
 */
AttendanceCreateResponse createAttendance(AttendanceCreate attendanceCreate);

/**
 * create attendance function
 * params:
 *   AttendanceHideCtrl
 *     - activityId | return by [createAttendance] 
 *     - isHide | is hide attendance  ex: true - hide, false - show
 */
AttendanceHideCtrlResponse attendanceHideCtrl(AttendanceHideCtrl attendanceHideCtrl);
```



#### Note
1. OpenApiClient instance should cache up, in order to use it next time.

