# LogAgent安装指南（Linux 版）
LogAgent 是日志服务（ULS）提供的日志采集客户端，用于快速上报日志数据。在云主机（UHost）中安装LogAgent之后，通过控制台即可下发采集配置、接入日志服务。如果是UK8S接入日志服务，不需要手动安装LogAgent，可直接在控制台上自动安装。

## 注意事项
* 目前LogAgent只支持Linux x86_64云主机
* 云主机上需要安装 wget 程序
* 云主机使用 systemd 或 SysV init 管理服务均可，安装脚本会根据系统自动适配，启动方式请参考[启动LogAgent](#_3-启动logagent)
* 需要具备root权限来完成LogAgent的安装
* 确定地域信息，比如华北（北京2）地域为：cn-bj2。支持的地域请参考：[地域和访问域名](/ulogservice/region_domain_name)

## 下载LogAgent
LogAgent文件保存在US3上，可以选择对应地域的地址进行下载。推荐使用内网下载地址，下载速度更快。

| 地域 | 内网地址 | 外网地址 |
| -- | -- | -- |
| 华北（北京2）| http://uls-logagent-cn-bj.ufile.cn-north-02.ucloud.cn/logagent.tar.gz | http://uls-logagent-cn-bj.cn-bj.ufileos.com/logagent.tar.gz |
| 华东（上海2）| http://uls-logagent-cn-sh2.internal-cn-sh2-01.ufileos.com/logagent.tar.gz | http://uls-logagent-cn-sh2.cn-sh2.ufileos.com/logagent.tar.gz |
| 华北（乌兰察布）| http://uls-logagent-cn-wlcb.internal-cn-wlcb.ufileos.com/logagent.tar.gz | http://uls-logagent-cn-wlcb.cn-wlcb.ufileos.com/logagent.tar.gz |
| 香港 | http://uls-logagent-hk.internal-hk-01.ufileos.com/logagent.tar.gz | http://uls-logagent-hk.hk.ufileos.com/logagent.tar.gz |
| 俄罗斯（莫斯科） | http://uls-logagent-rus-mosc.internal-rus-mosc.ufileos.com/logagent.tar.gz | http://uls-logagent-rus-mosc.rus-mosc.ufileos.com/logagent.tar.gz |
| 尼日利亚（拉各斯） | http://uls-logagent-afr-nigeria.internal-afr-nigeria.ufileos.com/logagent.tar.gz | http://uls-logagent-afr-nigeria.afr-nigeria.ufileos.com/logagent.tar.gz |
| 巴基斯坦（卡拉奇） | http://uls-logagent-pk-khi.internal-pk-khi.ufileos.com/logagent.tar.gz | http://uls-logagent-pk-khi.pk-khi.ufileos.com/logagent.tar.gz |
| 哈萨克斯坦（阿拉木图）| http://uls-logagent-kz-ala.internal-kz-ala.ufileos.com/logagent.tar.gz | http://uls-logagent-kz-ala.kz-ala.ufileos.com/logagent.tar.gz |
| 乌兹别克斯坦（塔什干）| http://uls-logagent-uz-tas.internal-uz-tas.ufileos.com/logagent.tar.gz | http://uls-logagent-uz-tas.uz-tas.ufileos.com/logagent.tar.gz |
| 美国（洛杉矶） | http://uls-logagent-us-ca.internal-us-ca-01.ufileos.com/logagent.tar.gz | http://uls-logagent-us-ca.us-ca.ufileos.com/logagent.tar.gz |
| 新加坡 | http://uls-logagent-sg.internal-sg-01.ufileos.com/logagent.tar.gz | http://uls-logagent-sg.sg.ufileos.com/logagent.tar.gz |
| 德国（法兰克福） | http://uls-logagent-ge-fra.internal-ge-fra.ufileos.com/logagent.tar.gz | http://uls-logagent-ge-fra.ge-fra.ufileos.com/logagent.tar.gz |
| 越南（胡志明） | http://uls-logagent-vn-sng.internal-vn-sng.ufileos.com/logagent.tar.gz | https://uls-logagent-vn-sng.vn-sng.ufileos.com/logagent.tar.gz |
| 台湾（台北） | http://uls-logagent-tw-tp.internal-tw-tp.ufileos.com/logagent.tar.gz | https://uls-logagent-tw-tp.tw-tp.ufileos.com/logagent.tar.gz |
| 泰国（曼谷） | http://uls-logagent-th-bkk.internal-th-bkk.ufileos.com/logagent.tar.gz | https://uls-logagent-th-bkk.th-bkk.ufileos.com/logagent.tar.gz |

使用如下命令安装：
```
wget $url && tar zxvf logagent.tar.gz -C /usr/local/
```
比如云主机在华北（乌兰察布），那么就可以使用如下命令（内网）：
```
wget http://uls-logagent-cn-wlcb.internal-cn-wlcb.ufileos.com/logagent.tar.gz && tar zxvf logagent.tar.gz -C /usr/local/
```

## 安装并启动LogAgent
### 1. 安装LogAgent
执行以下命令安装LogAgent。
```
cd /usr/local/logagent/ && ./logagent.sh region public_key private_key project_id
```
上述四个参数都是必填项，详细说明如下：

| 参数 | 实例 | 说明 |
| -- | -- | -- |
| region | cn-bj2 | LogAgent所在的地域，日志服务地域对应缩写请参考[地域和访问域名](/ulogservice/region_domain_name) |
| public_key | 4eZ****** | UCloud 账号管理里API密钥的公钥 |
| private_key | Fm8****** | UCloud 账号管理里API密钥的私钥 |
| project_id | org-****** | 日志主题所在的项目ID |

### 2. 设置机器标识
根据机器组的关联方式，选择对应的操作：
* 如果机器组使用IP地址：无需设置机器标识，可跳过当前步骤，参考：[机器组管理](/ulogservice/resource/machinegroup)完成配置
* 如果机器组使用机器标识：需要手动修改yml文件，在/usr/local/logagent/filebeat.yml文件的ulogservice下中增加标识列表。
示例：增加http和nginx两个标识，配置如下：
```
ulogservice:
    group_labels:
        - http
        - nginx
```


### 3. 启动LogAgent
LogAgent 支持 systemd 和 SysV init 两种服务管理方式，请先执行以下命令判断云主机是否支持 systemd：

```
if [ -d /run/systemd/system ]; then echo "systemd"; else echo "sysvinit"; fi
```

* 输出 `systemd`：系统支持 systemd，请参考[使用 systemd 启动](#使用-systemd-启动)
* 输出 `sysvinit`：系统不支持 systemd，请参考[使用 SysV init 启动](#使用-sysv-init-启动)

#### 使用 systemd 启动
执行以下命令启动LogAgent：
```
systemctl start logagent
```
使用如下命令观察LogAgent状态：
```
systemctl status logagent
```
加上开机自启动：
```
systemctl enable logagent
```

#### 使用 SysV init 启动
执行以下命令启动LogAgent：
```
service logagent start
```
使用如下命令观察LogAgent状态：
```
service logagent status
```
加上开机自启动（根据系统选择对应命令）：
```
chkconfig logagent on          # CentOS、RHEL 等
update-rc.d logagent defaults  # Debian、Ubuntu 等
```
