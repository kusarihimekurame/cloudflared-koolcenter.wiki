# 前言
Cloudflare推出了免费的Argo Tunnel，不管是内网还是公网都能建立连接，相比其他内网穿透软件，不需要准备vps，只需要域名就够了,  而且自带二重认证设置，比其他穿透软件更安全，就算公网暴露也不用去设置复制的防火墙，担心会受到攻击。
缺点就是在国内使用速度慢，而且优先使用基于udp的quic连接，由于国内对udp的环境不友好，只能降级到用http建立隧道。 

网上有很多nas教程，却没有路由器的教程，所以自制了路由器koolcenter用的软件，详细可以去[cloudflared-koolcenter](https://github.com/kusarihimekurame/cloudflared-koolcenter/releases)上下载。   

---


# 一、Cloudflare Argo Tunnel是什么？
Cloudflare 推出的 Argo Tunnel 本意是保护 Web 应用程序，连接服务器端口和 Cloudflare 节点，定位见下图（来自 Many services, one cloudflared[1]）
![Cloudflare Argo Tunnel运行原理图](https://img-blog.csdnimg.cn/f7b62b1a4da24117810948d0db7716f4.png)

# 二、使用步骤
## 1. [开始准备](https://developers.cloudflare.com/cloudflare-one/setup/)
**​​从 Cloudflare 仪表板开始**

 1. 在您的帐户主页上[Cloudflare dashboard](https://dash.cloudflare.com/)，单击Zero Trust图标。
 2. 在载入屏幕上，选择[团队名称](https://developers.cloudflare.com/cloudflare-one/glossary/#team-name)。
 3. 通过选择订阅计划并输入付款详细信息来完成注册。如果您选择了Zero Trust免费计划，请注意，此步骤仍然是必需的，但不会向您收费。
 4. 欢迎使用零信任仪表板！您的帐户已创建。现在，您可以浏览我们设计的一键式操作列表，以帮助您开始使用 Cloudflare Zero Trust的体验。
![在这里插入图片描述](https://img-blog.csdnimg.cn/c9097f834818439185d5d128ba20b6a1.png)



## 2. [创建隧道](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/install-and-setup/tunnel-guide/remote/)
**先决条件**
在开始之前，请确保：
 - [将网站添加到 Cloudflare](https://developers.cloudflare.com/fundamentals/get-started/setup/add-site/)。
 - [将您的域名服务器更改为 Cloudflare](https://support.cloudflare.com/hc/en-us/articles/205195708)。

 ### 1. 创建一个隧道
1. 登录到[Zero Trust dashboard](https://dash.teams.cloudflare.com/)，然后转到**Access** >**Tunnels**。

2. 选择**Create a tunnel**。

3. 输入隧道的名称。我们建议选择一个反映要通过此隧道连接的资源类型的名称（例如，enterprise-VPC-01）。

4. 选择**Save tunnel**。

5. 接下来，[您需要安装并运行它](https://github.com/kusarihimekurame/cloudflared-koolcenter/releases)。记录下面框中`sudo cloudflared service install`后面的一长串token代码，并写入安装后的token栏目中后提交。

![在这里插入图片描述](https://img-blog.csdnimg.cn/394b384d322544ca8f52e1e789cb4dbf.png)
![在这里插入图片描述](https://img-blog.csdnimg.cn/00939315f2d345f1b33f22cbc8e98ab6.png)


6. 命令运行完毕后，连接信息将显示在Zero Trust dashboard上。

### 2. 连接应用程序
按照以下步骤通过隧道连接应用程序。如果要连接网络，请跳到[Connect a network section](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/install-and-setup/tunnel-guide/remote/#connect-a-network)。

1. 在**Public Hostnames**选项卡中，从下拉菜单中选择一个应用程序，并指定任何子域或路径信息。

2. 指定服务。例如 **https://localhost**

3. 在**Additional application settings**下，指定要添加到隧道配置中的任何参数。

4. 选择**Save hostname**。

### 3. 连接网络
请按照以下步骤通过隧道连接专用网络。

1. 在**Private Networks**选项卡中，添加 IP 或 CIDR。

2. 选择**Save private networks**。

### 4. 查看您的隧道
保存隧道后，您将被重定向到**Tunnels**页面。查找要列出的新隧道及其活动连接器。
![在这里插入图片描述](https://img-blog.csdnimg.cn/fcd66ae2de274894ac567e428305e992.png)
# 三、Access 中的 Web 应用程序
Cloudflare Access 允许您通过充当身份聚合器或代理来保护您的 Web 应用程序。用户只有在满足您要引入的条件时才能登录到应用程序。
![在这里插入图片描述](https://img-blog.csdnimg.cn/9cba2c0054894b6da84009e3c1fbbd25.png)
您可以保护两种类型的 Web 应用程序：SaaS 和自托管。

- [SaaS applications](https://developers.cloudflare.com/cloudflare-one/applications/configure-apps/saas-apps/)由您的团队所依赖的应用程序组成，这些应用程序不是由您的组织托管的。例子包括Salesforce和Workday。要保护 SaaS 应用程序，您必须将 Cloudflare Access 与 SaaS 应用程序的 SSO 配置集成。

- [Self-hosted applications](https://developers.cloudflare.com/cloudflare-one/applications/configure-apps/self-hosted-apps/)由您在自己的环境中托管的内部应用程序组成。这些可以是 Atlassian 套件等工具的数据中心版本，也可以是您自己的团队创建的应用程序。要保护自托管应用程序，您必须使用 Cloudflare 的 DNS（[full setup](https://developers.cloudflare.com/dns/zone-setups/full-setup/)或[partial CNAME setup](https://developers.cloudflare.com/dns/zone-setups/partial-setup/)）并将[应用程序连接](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/)到Cloudflare。

- [Cloudflare Dashboard SSO](https://developers.cloudflare.com/cloudflare-one/applications/configure-apps/dash-sso-apps/) 是一种特殊类型的 SaaS 应用程序，用于管理 Cloudflare 仪表板的 SSO设置，并具有有限的管理员编辑权限。

下面只说明下最简单的Self-hosted applications，只允许指定邮箱的才能访问的设置方法。
## [Self-hosted applications](https://developers.cloudflare.com/cloudflare-one/applications/configure-apps/self-hosted-apps/)
Cloudflare Access 允许您使用现有身份提供商提供身份验证层来控制谁有权访问您的应用程序，从而安全地将内部工具和应用程序发布到 Internet。
![在这里插入图片描述](https://img-blog.csdnimg.cn/f6ddf511ad9a46b4a5a472cbeb9c1c08.png)
### 1. 添加您的应用程序
1. 在[Zero Trust dashboard](https://dash.teams.cloudflare.com/)，导航到**Access**>**Applications**。

2. 单击**Add an application**。

3. 选择**Self-hosted**。
现在可以开始配置应用程序了。

4. 选择**应用程序名称**并设置**会话持续时间**。

> 应用程序的会话持续时间将确定提示用户向配置的提供程序进行身份验证的最小频率。如果希望用户每次到达应用程序时都提示用户进行身份验证，请选择**无持续时间，立即过期(No duration, expires immediately)**。

![在这里插入图片描述](https://img-blog.csdnimg.cn/0975f3a28f614f9aaf5a835f9629181c.png)

5. 从**Application domain**下的下拉菜单中，选择将代表应用程序的主机名。主机名必须是您的 Cloudflare 帐户中的活动区域。

6. Identity Providers选择允许所有人，这里不讨论Identity Providers的设置方法，直接跳过。
7. 选择Next
### 2. 添加策略
现在可以配置策略来控制谁可以访问你的应用。

要详细了解政策的运作方式，请阅读我们的[Policies section](https://developers.cloudflare.com/cloudflare-one/policies/)。

1. 首先，为规则指定名称。这是必填字段。

2. 指定策略操作。

3. 在**Configure a rule**框中指定一个或多个规则。您可以根据需要添加任意数量的包含、异常或要求语句。
最简单的就是选择Email，然后写入对应的邮箱，之后访问家里设备时，只需要输入对应的邮箱，邮箱就能收到验证码(如果输入其他没有在策略里的邮箱，邮箱是无法收到验证码的)。   
![在这里插入图片描述](https://img-blog.csdnimg.cn/ef583f54b2ec43469b78b6af934da47d.png)


4. 单击**Next**将应用程序添加到 Access。

---

# 总结
以上就是要讲的内容，本文仅仅简单介绍了Cloudflare隧道的使用，以及建立安全访问策略方法。
