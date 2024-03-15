使用 Docker 镜像安装 ERPNext
Docker 镜像，你可以把它理解为一个包含了一个软件所有组件的安装包，我们要做的就是将这个安装包下载到服务器上，然后运行里面的命令就可以了。而需要运行的指令列表以及配置，其实 ERPNext 项目作者已经帮我们做好了，这个文件就是：`pwd.yml`, 具体文件地址为：[https://github.com/frappe/frappe_docker/blob/main/pwd.yml](https://link.zhihu.com/?target=https%3A//github.com/frappe/frappe_docker/blob/main/pwd.yml)

它其实是一个 `docker-compose 配置文件，我们只需要用 docker-compose 这个命令行工具去运行它就好了，只需要一个命令，这个就是我上文中提到的 `一键安装脚本`。

安装 Docker, docker-compose 命令行工具
服务器推荐使用 Ubuntu 22.04，这样这两个工具的安装就会非常简单，也是一个命令就完事了：

sudo apt install docker.io docker-compose -y
如果是其他操作系统，可以自行搜索如何安装这两个工具。

一键安装 ERPNext
我们先将那个安装脚本下载到服务器上：

wget https://raw.githubusercontent.com/frappe/frappe_docker/main/pwd.yml
然后就可以一键安装了：

## 预览安装步骤和结果
docker-compose -f pwd.yml up

## 确认没问题之后，运行下面的命令隐藏日志输出到屏幕
docker-compose -f pwd.yml up -d
之后，访问服务器的 `8080 端口应该就能看到网站页面了：`localhost:8080`。

第一次会提示输入用户名、密码，ERPNext 也给出了答案：

username: Administrator, password: admin
之后，配置自己的企业信息，就可以愉快玩耍了~！

ERPNext 内容很多，配置很多，它也搭配了很好的文档，方便我们入门：

[ERPNext 官方文档](https://link.zhihu.com/?target=https%3A//docs.erpnext.com/docs/v13/user/manual/en/introduction)


