TGEEK WAN Guard V1.3.0 安装说明
=================================

上传 tgeek-wan-guard_1.3.0_all.ipk 到 /tmp 后：
sha256sum /tmp/tgeek-wan-guard_1.3.0_all.ipk
opkg install /tmp/tgeek-wan-guard_1.3.0_all.ipk

升级保留原 enabled 状态；不会擅自开启。
LuCI：服务 -> TGEEK WAN Guard
勾选启用并点击保存应用即可；取消勾选并保存应用即可停用。

新增恢复流程：
1. 正常状态不 Ping。
2. 仅 WAN ifdown 事件触发恢复。
3. carrier=0 时等待物理链路恢复，未恢复前不做无效 Ping。
4. 链路可用后先 Ping 223.5.5.5、119.29.29.29（绑定 PPPoE 三层设备）；任意一个成功且接口 up/有 IPv4 即恢复。
5. Ping 失败立即 ifdown/ifup WAN 重拨。
6. 默认每 60 秒重复检查和重拨，最多 600 秒。
7. 600 秒仍未恢复 WAN 连通性，按配置执行整机重启。

默认参数：
interface=wan
recovery_wait=600
retry_interval=60
ping_targets='223.5.5.5 119.29.29.29'
ping_count=1
ping_timeout=2
boot_grace=600
reboot_cooldown=1800
reboot_on_pppoe_failure=1

可选诊断：
/usr/sbin/tgeek-wan-guard test
/usr/sbin/tgeek-wan-guard status
/usr/sbin/tgeek-wan-guard diagnostics
logread -e tgeek-wan-guard

注意：
本版本只在 ifdown 事件中 Ping；不能发现 WAN 接口一直 up 但运营商上游突然黑洞的故障。
静态打包和语法检查通过，尚未在目标 OpenWrt 设备进行实机断线测试。
