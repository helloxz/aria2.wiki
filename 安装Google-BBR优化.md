如果您服务器位于海外，由于网络原因，在线播放视频或取回本地速度可能较慢，可以安装Google BBR进行优化。注意：请勿在生产服务器尝试，因为一旦安装BBR出现内核升级失败系统将无法启动。

### 一键安装BBR
```
wget --no-check-certificate https://github.com/teddysun/across/raw/master/bbr.sh
chmod +x bbr.sh
./bbr.sh
```

> 参考：[CentOS一键升级内核并开启Google BBR](https://www.xiaoz.me/archives/7945)