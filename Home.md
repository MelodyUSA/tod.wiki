## 翻墻

注意事项：
```
建议卸载国产杀毒软件等安全类软件，至少翻墙时不要用它们。国产杀毒软件，比如360安全卫士、360杀毒软件、腾讯管家、金山卫士。
这些软件会干扰翻墙软件，并且时刻读取着后台进程，收集数据到自家服务器，和GFW共享数据。
用来上网的浏览器也不能用国产的，一些国产浏览器内置的DNS和一堆流氓读取权限会泄露你访问的网站。
```

### PC 翻墻
大致解释一下翻墙的流程，才知道翻墙要做什么。

简单来说翻墙就是将数据包加密伪装，骗过GFW，发送到境外服务器，由服务器解密后，拿到真实的访问请求，再替我们访问目标网站，并由相同的路径和方法把网站返回的数据再发送回来。

```
(发送请求)     （加密伪装）           （解密加密）
  浏览器<------>代理工具<-----|墙|----->服务器<----->目标网站
```

所以需要用到代理工具和一个安全隐私的浏览器。

需要用到的软件我打包在压缩包里，都是从官网下载的，安全无毒无后门，放心用。
- Firefox 浏览器  `Firefox Installer.exe`
- v2rayN 代理工具  `v2rayN-With-Core.zip`
---
#### 1.  先安裝 Firefox 浏览器，用我提供的 `Firefox Installer.exe`
#### 2. 为浏览器安装 socks5 插件，
 一会儿要用插件把浏览器的流量指向代理软件的端口。
 - 在 ≡ 选单找到 `扩展和主题`，或者 Ctrl+Shift+A 唤出，搜索关键字 `proxy` 。

  ![dsaf|100](https://i.mji.rip/2023/08/06/3c24a72a220f3ea486be23d5c9250e94.md.png)
  
  搜索结果第一个就是。安装这个叫 `FoxyProxy` 插件

  ![663705d310|66](https://i.mji.rip/2023/08/06/663705d310088a67040b3e2862f88461.md.png)

```
以上两项可以拿任何国外公司的浏览器和同类功能的插件替代，
比如谷歌的 chrome 浏览器和插件 SwitchyOmega
```

#### 3. 解压 `v2rayN-With-Core.zip` ，并运行 `v2rayN.exe`
#### 4. 导入服务器节点
复制下面这段URL，回到 `v2rayN` ，Ctrl+v 粘贴
```
vmess://ew0KICAidiI6ICIyIiwNCiAgInBzIjogInd3dy5kb25ndGFpd2FuZy5jb20iLA0KICAiYWRkIjogImRvbmd0YWl3YW5nMi5jb20iLA0KICAicG9ydCI6ICI0NDMiLA0KICAiaWQiOiAiMjVhOWYzYjktMWU2ZC00MGJkLTk2OGItZTA4MThjMWIxOTZmIiwNCiAgImFpZCI6ICIwIiwNCiAgInNjeSI6ICJhdXRvIiwNCiAgIm5ldCI6ICJ3cyIsDQogICJ0eXBlIjogIm5vbmUiLA0KICAiaG9zdCI6ICIyLmZyZWVrMS54eXoiLA0KICAicGF0aCI6ICIvZG9uZ3RhaXdhbmcuY29tIiwNCiAgInRscyI6ICJ0bHMiLA0KICAic25pIjogIiIsDQogICJhbHBuIjogIiINCn0=
```
   
- 也可以在 `服务器` 选单，点 `从剪贴板导入批量URL`.

  ![367c2ea40aaf5a96b0ae76a229051635.png|300](https://i.mji.rip/2023/08/06/367c2ea40aaf5a96b0ae76a229051635.png)

- 这是一个新加坡节点。选中它按Enter，颜色高亮代表是当前连结的目标服务器。

  按下 Ctrl+R 测试延迟，有数字代表可以正常连结

  ![cbb60ea2b179a3a5e1f2f9e9f712ee30.png](https://i.mji.rip/2023/08/06/cbb60ea2b179a3a5e1f2f9e9f712ee30.png)

- 窗口下方会打印日志，留意这里显示的几项信息。
  
  ![e6804c86d3f58eecfdf4d8638475d284.png](https://i.mji.rip/2023/08/06/e6804c86d3f58eecfdf4d8638475d284.png)

- v2rayN 运行后会监听本地 host 的两个端口。这个 `10808` 就是我的 v2ray 监听的 socks 端口号

  `系统代理`  和 `路由` 这两项请设置成跟图中一样。具体理由先不解释，主要是防止DNS泄露。

#### 5. 回到 Firefox 设置插件。打开插件的 `选项`，然后  `添加代理`
![94210aaccf83a2eb917d1ff4423b8800.png|200](https://i.mji.rip/2023/08/06/94210aaccf83a2eb917d1ff4423b8800.png)

  名称随便取。
  
  `代理类型` 选择 SOCKS 5，
  
  `代理 IP` 填入本机的回环地址 127.0.0.1，
  
  `端口` 写 v2rayN 监听的 sock5 端口号。
  
  用户名和密码留白就行，保存后，再回到插件选单中启用它。

![9f85ad664](https://i.mji.rip/2023/08/06/9f85ad664d1b433a7e9ae3a91ab900f3.md.png)

![d3de8](https://i.mji.rip/2023/08/06/d3de8df4e6be4ab4760a0f8f01d8f724.png)

这样，浏览器的所有流量就会指向v2rayN监听的 socks 端口。

到此为止，浏览器就可以正常访问被墙的网站了。

以上设置的 v2rayN 不作全局代理也不开启系统代理，所以本机上的其他软件不会受此影响，仍然是走国内的网络。

只有设置了socks 5 代理或 http 代理并把端口指向 v2rayN的软件才会翻墙上网。

另外由于路由设置是 `绕过大陆` 模式，所以浏览器访问国内网站也会是直连，不会走海外服务器节点。