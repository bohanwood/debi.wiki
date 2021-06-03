![VNIC](https://user-images.githubusercontent.com/8384161/120642693-c8a87d80-c4a7-11eb-9e29-6c636abe0005.png)

控制台进入机器详情页面，再点击链接进入所属 Subnet

![Subnet](https://user-images.githubusercontent.com/8384161/120643127-597f5900-c4a8-11eb-860b-7311f9ed1b24.png)

可以看到这里的 IPv6 子网 CIDR 是 `/64`

如果你机器的 IPv6 是 `2600:1000:2000:3000:4000:5000:6000:7000`，那么在命令中添加

```
--ip 2600:1000:2000:3000:4000:5000:6000:7000/64 --gateway none
```
即可。默认会使用 Google 的 IPv6 DNS，也可以通过 `--dns` 选项指定其他（如 NAT64）DNS 服务器。