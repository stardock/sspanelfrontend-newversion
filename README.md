# sspanelfrontend-newversion
New version...

Please have a reference with below article to have basic application installed first:  
`https://github.com/stardock/sspanelfrontend/tree/master`  
sspanel repo:  
`https://github.com/Anankke/SSPanel-UIM`  
sspanel guide:  
`https://docs.sspanel.io/docs/installation/manual-install`  
Current required application:  
```
nginx 1.22
php 8.2
MariaDB 10.11
Redis 7.0
```

php optimze  
```
Enable function: exec
Install plugin: fileinfo, opcache, redis, gmp, yaml
memory_limit: 192MB
```

Attention
You need to run php xcat clientdownload first and then apply the permission
```
# 设置基础权限
chown -R www:www /www/wwwroot/yourdir
find /www/wwwroot/yourdir -type d -exec chmod 755 {} \;
find /www/wwwroot/yourdir -type f -exec chmod 644 {} \;

# 设置需要写权限的目录
chmod -R 777 /www/wwwroot/yourdir/storage
chmod 775 /www/wwwroot/yourdir/public/clients

# 确保 storage 子目录存在且可写
mkdir -p /www/wwwroot/yourdir/storage/framework/smarty/{cache,compile}
mkdir -p /www/wwwroot/yourdir/storage/framework/twig/cache
chmod -R 777 /www/wwwroot/yourdir/storage/framework

# 配置文件权限（初次安装）
chmod 664 /www/wwwroot/yourdir/config/.config.php
chmod 664 /www/wwwroot/yourdir/config/appprofile.php
```  

