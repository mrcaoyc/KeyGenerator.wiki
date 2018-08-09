## GenericKeyGenerator

内部逻辑使用的是Twitter_Snowflake，其中：
- 1位标识
- 41位时间截(毫秒级)
- 10位的数据机器位
- 12位序列

刚好64位。


HostNameKeyGenerator，IPKeyGenerator，IPSectionKeyGenerator都是GenericKeyGenerator的子类，主要是计算workerid，每一种方式都需要有独特的规则。


## HostNameKeyGenerator
根据主机名称来计算workerid，要求主机名称中需要保护数字序号，并且不重复。    
例如：公司名-部门名-服务名-环境名-编号

## IPKeyGenerator
取IP二进制的最后10位，作为workerid

## IPSectionKeyGenerator
因为workerId最大限制是2^10，我们生成的workerId只要满足小于最大workerId即可。    
1.针对IPV4:   IP最大 255.255.255.255。而（255+255+255+255) < 1024。
 因此采用IP段数值相加即可生成唯一的workerId，不受IP位限制。     
2.针对IPV6:
IP最大ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff
 为了保证相加生成出的workerId < 1024,思路是将每个bit位的后6位相加。这样在一定程度上也可以满足workerId不重复的问题。
使用这种IP生成workerId的方法,必须保证IP段相加不能重复
