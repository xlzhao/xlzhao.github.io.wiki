##########################
# 安装 bbcp
wget http://www.slac.stanford.edu/~abh/bbcp/bin/amd64_linux26/bbcp # 不同平台选择不同版本
# 移动到 /usr/local/bin
mv bbcp /usr/local/bin
# 安装依赖
yum install openssl* -y

#########
# bbcp 命令
bbcp -k -a /tmp/bbcp_checkpoint -r -P 2 -V -f -s 16 <local filepath> <user>@<ip>:<target path>