## 安装步骤
1. 安装 bbcp

   `wget http://www.slac.stanford.edu/~abh/bbcp/bin/amd64_linux26/bbcp   #不同平台选择不同版本`

2. 移动到 /usr/local/bin

    `mv bbcp /usr/local/bin`

3. 安装依赖

    `yum install openssl* -y`

## 使用方法
- bbcp 命令

    `bbcp -k -a /tmp/bbcp_checkpoint -r -P 2 -V -f -s 16 <local filepath> <user>@<ip>:<target path>`