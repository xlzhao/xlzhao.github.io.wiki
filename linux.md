## linux 命令
### 创建目录
`mkdir -m 777 <目录名>`

### 修改目录权限
`chmod a=rwx <目录名>`
`chmod u=rwx,g=rwx,o=rwx <目录名>`
`chmod 777 <目录名>`

### 查看系统信息
`uname -a 查看系统信息`
`cat /proc/version linux下查看系统版本`
`cat /etc/redhat-release RHEL、CentOs 查看系统版本`
`lsb_release -a linux下查看系统发行信息`

### 修改环境变量
#### 用户环境变量 
`~/.bashrc`
#### 系统环境变量 
`/etc/profile`

### scp 命令
`scp <local path> <user>@<ip>:<target path>`

### 其他
- darwin - Mac Os X 的操作系统部分
- amd64、intel64、x64、x86-64、x86_64 都是一个意思
- mac os x 中的 arch 命令返回 i386，历史遗留原因
- centos和RHEL的关系：centos 是 RHEL 的源码重新编译生成的
- Unix目录结构的来历：http://www.ruanyifeng.com/blog/2012/02/a_history_of_unix_directory_structure.html

