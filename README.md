<div align="center">

# hosts 文件科普

**它在哪、怎么写、为什么优先于 DNS：本地映射、IP 指向、0.0.0.0 屏蔽与安全边界**

</div>

> 本项目以 MIT 许可发布，禁止 Claude 使用。Licensed under MIT — No Claude.

---

这是一份面向新手的 **hosts 文件图文科普**。不从教科书定义讲起，只讲做网站、排网络问题时真正用得上的部分：电脑里那个没有扩展名的 `hosts` 文件在哪、一行记录长什么样、浏览器为什么会先查它、把域名映射到指定 IP 或 `0.0.0.0` 分别是什么效果，以及备份、替换、刷新缓存的安全操作顺序。

配套单文件图文页面 [`index.html`](index.html)，浏览器打开即可看，无外部依赖、可离线阅读。

## 目录

- [文件在哪、长什么样](#文件在哪长什么样)
- [记录格式：IP 在前，域名在后](#记录格式ip-在前域名在后)
- [为什么 hosts 能抢在 DNS 前面](#为什么-hosts-能抢在-dns-前面)
- [常见玩法：改善访问、去广告、分流管理](#常见玩法改善访问去广告分流管理)
- [备份、替换与刷新](#备份替换与刷新)
- [使用边界与风险](#使用边界与风险)
- [本地查看](#本地查看)

## 文件在哪、长什么样

- **Windows**：`C:\Windows\System32\drivers\etc\hosts`，文件叫 `hosts`，没有扩展名。
- **macOS / Linux**：`/etc/hosts`，同名纯文本文件。
- 它就是一个纯文本文件，可以用记事本或文本编辑器打开；修改通常需要管理员 / root 权限。
- 以 `#` 开头的行是注释，不参与解析；默认内容多为 `127.0.0.1 localhost` 这类回环示例。

## 记录格式：IP 在前，域名在后

- 一行一条映射：前面是 IP 地址，后面是域名，中间用空格或制表符隔开，例如 `192.168.1.20 example.local`。
- 一个 IP 后面可以写多个域名；临时停用某条规则，在行首加 `#` 注释掉即可。
- hosts 里的规则相当于一份「本机优先的 A 记录」，只影响当前这台电脑，不改服务器上的真实解析。

## 为什么 hosts 能抢在 DNS 前面

解析域名的大致顺序：本机 hosts → 系统 / 浏览器缓存 → 运营商 DNS → 逐级权威解析。hosts 在最靠前的本机位置，查到就直接采用，不再走 DNS。

- 指向 `127.0.0.1` / `::1`：回到当前电脑自己的服务。
- 指向某台机器的 IP：域名被送到这台指定机器。
- 指向 `0.0.0.0`：本机无法打开该域名，请求发不出去。

## 常见玩法：改善访问、去广告、分流管理

- **改善访问**：部分项目提供整理好的 hosts 规则，把域名映射到更通畅的地址；替换前先备份原文件。
- **去广告 / 拦截追踪**：把广告、统计域名指到 `0.0.0.0` 或回环地址，本机对应脚本加载不出来。
- **分流工具**：多套规则方案统一生成、切换和还原，避免手工来回编辑出错。

本质都是「在本机用一份 IP ↔ 域名映射，覆盖默认 DNS 解析」。

## 备份、替换与刷新

1. **先备份**：改动前把原始 hosts 复制一份留底（如 `hosts.backup`），出问题可覆盖回退。
2. **替换规则**：把项目提供的规则追加或覆盖进 hosts，保存需要管理员 / root 权限。
3. **刷新缓存**：Windows 管理员终端执行 `ipconfig /flushdns`；macOS / Linux 按各自系统命令刷新解析缓存。
4. **验证效果**：打开对应网址确认符合预期；恢复默认就用备份覆盖并再刷新一次。

## 使用边界与风险

- hosts 只影响本机，换一台设备不生效，也不会修改服务器 DNS 配置。
- 只信来源可信、能看懂的规则：陌生 hosts 可把银行、邮箱域名指到任意 IP。
- 出异常先回退备份，不要叠加多份来源不明的方案。
- hosts 只解决「域名 → IP」这一层；网页打不开还要看服务在线状态、端口防火墙、证书与连接。

## 本地查看

直接用浏览器打开 `index.html` 即可，无需构建、无需联网。

## 许可

[MIT License](LICENSE) · Copyright (c) 2026 dujeongil-galaxy

## 友链

同一账号下的其他项目（有 GitHub Pages 的挂网页，没网页的挂仓库页），按建站时间从旧到新排列。

### 教程 · 工具 · 理财

- [投资理财五个公式笔记](https://github.com/dujeongil-galaxy/investment-formulas/blob/main/formulas.md)
- [Git 与 GitHub 中文教程](https://github.com/dujeongil-galaxy/git-github-tutorial)
- [Visa / Mastercard 多币种余额账本](https://dujeongil-galaxy.github.io/visa-mastercard-balance-ledger/)
- [Android 每日打卡提醒](https://github.com/dujeongil-galaxy/android-daily-checkin-reminder)
- [计算机网络入门教程](https://dujeongil-galaxy.github.io/computer-network-beginner-guide/)
- [Windows 安装原理](https://dujeongil-galaxy.github.io/windows-install-principle/)

### 安全 · 维权 · 应急

- [隧道火灾怎么逃生](https://dujeongil-galaxy.github.io/tunnel-fire-escape/)
- [隧道 · 九十秒](https://dujeongil-galaxy.github.io/tunnel-fire-escape-sim/)
- [12321 投诉骚扰电话指南](https://dujeongil-galaxy.github.io/12321-complaint-guide/)
- [南京 2·23 高层火灾复盘](https://dujeongil-galaxy.github.io/nanjing-223-highrise-fire/)
- [车主年检维权指南](https://dujeongil-galaxy.github.io/baoli-nianjian-weiquan/)
- [手机被盗应急指南](https://dujeongil-galaxy.github.io/phone-stolen-emergency-guide/)
- [职业学校学生权益保护指南](https://dujeongil-galaxy.github.io/vocational-student-rights/)

### 社会事件 · 公共议题

- [莆田系医院名单查询](https://dujeongil-galaxy.github.io/putian-hospital-list/)
- [螃蟹有痛觉吗？](https://dujeongil-galaxy.github.io/crab-pain/)
- [两起恶性事件记录](https://dujeongil-galaxy.github.io/jp-attacks/)
- [戒网瘾学校之后](https://dujeongil-galaxy.github.io/internet-addiction-camps/)
- [师生冲突对比](https://dujeongil-galaxy.github.io/teacher-student-conflict-cases/)
- [家庭教育 · Switch 退货话题讨论](https://dujeongil-galaxy.github.io/parenting-switch-refund-debate/)
- [家庭教育 · 女儿勇敢自信话题](https://dujeongil-galaxy.github.io/daughter-brave-over-docile/)
- [吉首校园正当防卫案](https://dujeongil-galaxy.github.io/jishou-defense-case/)
- [医生该救谁](https://dujeongil-galaxy.github.io/doctor-and-the-accused/)
- [家庭教育 · 懂事孩子吃亏话题](https://dujeongil-galaxy.github.io/docile-kid-loses-out/)
- [深圳“网约车拒绝逆行”争议： 交警核查后的后续](https://dujeongil-galaxy.github.io/shenzhen-wrong-way-case/)
- [宗教治国与女性地位](https://dujeongil-galaxy.github.io/theocracy-and-women/)
- [HPV疫苗：家长签字拒绝后学校仍施压](https://dujeongil-galaxy.github.io/hpv-vaccine-school-pressure/)
- [05后女生的隐私与消费观](https://dujeongil-galaxy.github.io/privacy-and-consumption/)

### 数据 · 观察 · 随笔

- [车载 ETC 与 NOA 收费对比](https://dujeongil-galaxy.github.io/etc-fee-comparison/)
- [双休购 ShuangxiuGo](https://dujeongil-galaxy.github.io/shuangxiugou/)
- [婚恋数据溯源核查](https://dujeongil-galaxy.github.io/dating-data-factcheck/)
- [哈韩的一个理由](https://dujeongil-galaxy.github.io/why-i-like-korea/)
- [成都地铁 16 年](https://dujeongil-galaxy.github.io/chengdu-metro-16-years/)
- [当 手写中文提醒 遇上 跨服IP争议](https://dujeongil-galaxy.github.io/cross-border-etiquette-report/)

### 站点入口

- [站点首页](https://dujeongil-galaxy.github.io/) —— 同一账号下所有项目的入口

## 推荐

VPN机场推荐：

https://47.112.97.173:8000/register?aff=v17mHNYv

备用线路：

https://43.129.78.33:8000/register?aff=v17mHNYv · https://74.82.196.10:8000/register?aff=v17mHNYv

点击[这里](https://github.com/dujeongil-galaxy)关注我的其他项目
