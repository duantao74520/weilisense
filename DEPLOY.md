# 部署教程

把维力传感官网部署到自己的服务器和域名。按顺序做完第 1 至 6 步即可上线。

教程以正式域名 `weilisense.com` 为例，使用其他域名时请自行替换。**本仓库是公开的，不要把服务器密码、密钥或证书提交到这里。**

## 先了解这几点

- 这是一个**纯静态网站**：只有网页、图片和三维模型文件，总共约 10 MB。不需要数据库、PHP、Java 或 Node.js，任何能放静态文件的服务器都可以。
- 本仓库的 `gh-pages` 分支就是**打包好的成品**，下载后放到服务器即可，不需要编译。
- 网站运行时不加载外部网站的脚本、字体或图片。
- 网站源码不在本仓库。只部署不需要源码；要修改网站内容，见[第 8 节](#8-以后更新网站)。

## 需要准备什么

| 项目 | 说明 |
|---|---|
| 服务器 | 1 核 1 GB 即可。国内访问建议选国内机房 |
| 服务器权限 | 能上传文件、修改网站配置 |
| 域名解析权限 | 能修改域名的 A 记录或 CNAME 记录 |
| ICP 备案 | 国内服务器必须有。域名已备案但换了云服务商时，要在新服务商处办理“接入备案” |
| HTTPS 证书 | 可在云服务商控制台申请，Linux 也可用 certbot 自动申请 |

## 1. 备份旧网站

如果域名下已有网站，先把旧网站的全部文件和服务器配置打包下载，并记下当前的域名解析记录。出问题时可以恢复。

## 2. 下载网站文件

```bash
git clone --depth 1 -b gh-pages https://github.com/duantao74520/weilisense.git site
```

没有 Git，或国内连接 GitHub 不稳定时，可在浏览器打开仓库页面，点击 **Code → Download ZIP**，下载后解压。

## 3. 把网址改成正式域名

网页里写有当前发布地址，用于搜索引擎收录、微信分享卡片和 404 页面。不改也能打开，但搜索引擎会认为正式网址是 GitHub 上的那个。

先看是否需要改。在网站文件夹里运行，**没有任何输出就跳过这一步**：

```bash
grep -rl 'duantao74520.github.io' --include='*.html' --include='*.xml' --include='*.txt' .
```

**Linux 或 macOS**，在网站文件夹里运行。`NEW` 填正式网址，结尾的 `/` 不能少：

```bash
export NEW='https://weilisense.com/'
find . -type f \( -name '*.html' -o -name '*.xml' -o -name '*.txt' \) -exec perl -pi -e 's#\Qhttps://duantao74520.github.io/weilisense/\E#$ENV{NEW}#g' {} +
perl -pi -e 's#<base href="/weilisense/" />#<base href="/" />#' 404.html
```

**Windows**，在网站文件夹里打开 PowerShell 运行：

```powershell
$new = 'https://weilisense.com/'
$utf8 = New-Object System.Text.UTF8Encoding($false)
Get-ChildItem -Recurse -File | Where-Object { $_.Extension -in '.html', '.xml', '.txt' } | ForEach-Object {
  $t = [IO.File]::ReadAllText($_.FullName, $utf8)
  $t = $t.Replace('https://duantao74520.github.io/weilisense/', $new).Replace('<base href="/weilisense/" />', '<base href="/" />')
  [IO.File]::WriteAllText($_.FullName, $t, $utf8)
}
```

改完再运行一次上面的检查命令，应当没有输出。Windows 用这一条检查：

```powershell
Get-ChildItem -Recurse -File -Include *.html, *.xml, *.txt | Select-String 'duantao74520.github.io' -List
```

以上命令假设网站放在域名根目录。如果放在子目录（例如 `https://weilisense.com/site/`），`NEW` 写完整地址，`<base href="/" />` 也要改成 `<base href="/site/" />`。

## 4. 放到服务器

三种方式选一种：

| 现有条件 | 选择 |
|---|---|
| Linux 服务器 | [方式 A：Nginx](#方式-anginx) |
| Windows 服务器或 Windows 虚拟主机 | [方式 B：IIS](#方式-biis) |
| 没有服务器，不想维护服务器 | [方式 C：对象存储加 CDN](#方式-c对象存储加-cdn) |

### 方式 A：Nginx

以 Ubuntu 或 Debian 为例。先安装 Nginx：

```bash
sudo apt update && sudo apt install -y nginx rsync
```

每个版本放在单独的文件夹，用 `current` 指向正在使用的版本，方便回退。在网站文件夹里运行：

```bash
V=$(date +%Y%m%d-%H%M)
sudo mkdir -p /var/www/weilisense/$V
sudo rsync -a --exclude .git --exclude README.md --exclude DEPLOY.md ./ /var/www/weilisense/$V/
sudo ln -sfn /var/www/weilisense/$V /var/www/weilisense/current
```

新建 `/etc/nginx/conf.d/weilisense.conf`，内容如下：

```nginx
server {
    listen 80;
    server_name weilisense.com www.weilisense.com;
    root /var/www/weilisense/current;
    index index.html;
    charset utf-8;

    # 压缩：网页、脚本和三维模型
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/css application/javascript text/javascript application/json application/xml text/xml image/svg+xml model/gltf-binary;

    # 网页：每次都向服务器确认，更新后立即生效
    location / {
        try_files $uri $uri/ =404;
        add_header Cache-Control "no-cache";
    }

    # 脚本、样式和字体：文件名随内容变化，可长期缓存
    location /assets/ {
        add_header Cache-Control "public, max-age=31536000, immutable";
    }

    # 图片：缓存一天
    location ~ ^/(img|share)/ {
        add_header Cache-Control "public, max-age=86400";
    }

    # 三维模型：缓存一天，并声明文件类型
    location ~ \.glb$ {
        types { }
        default_type model/gltf-binary;
        add_header Cache-Control "public, max-age=86400";
    }

    error_page 404 /404.html;
}
```

检查配置并生效：

```bash
sudo nginx -t && sudo systemctl reload nginx
```

域名解析切换之前，可以先在服务器上测试，应返回 `200`：

```bash
curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: weilisense.com' http://127.0.0.1/
```

### 方式 B：IIS

1. 把网站文件上传到站点的物理路径，例如 `C:\inetpub\weilisense`。虚拟主机一般用 FTP 上传到网站根目录，例如 `htdocs` 或 `wwwroot`。
2. 根目录里已有旧网站时，先按第 1 步备份，再清空旧文件。否则旧的 `index.asp`、`default.html` 等文件可能会被优先打开。
3. 在网站根目录新建 `web.config`，内容如下。如果原来就有这个文件，先备份再替换。
4. 在 IIS 管理器中确认站点绑定了 `weilisense.com` 和 `www.weilisense.com`。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>
    <defaultDocument enabled="true">
      <files>
        <clear />
        <add value="index.html" />
      </files>
    </defaultDocument>
    <staticContent>
      <remove fileExtension=".glb" />
      <mimeMap fileExtension=".glb" mimeType="model/gltf-binary" />
      <remove fileExtension=".webp" />
      <mimeMap fileExtension=".webp" mimeType="image/webp" />
      <remove fileExtension=".woff2" />
      <mimeMap fileExtension=".woff2" mimeType="font/woff2" />
    </staticContent>
    <httpErrors errorMode="Custom" existingResponse="Replace">
      <remove statusCode="404" />
      <error statusCode="404" path="404.html" responseMode="File" />
    </httpErrors>
    <urlCompression doStaticCompression="true" />
  </system.webServer>
  <location path="assets">
    <system.webServer>
      <staticContent><clientCache cacheControlMode="UseMaxAge" cacheControlMaxAge="365.00:00:00" /></staticContent>
    </system.webServer>
  </location>
  <location path="img">
    <system.webServer>
      <staticContent><clientCache cacheControlMode="UseMaxAge" cacheControlMaxAge="1.00:00:00" /></staticContent>
    </system.webServer>
  </location>
</configuration>
```

`.glb`、`.webp` 和 `.woff2` 三项不能省。IIS 不认识的文件类型会返回 404，表现为首页机器人或图片不显示。

如果保存后整个网站报 500 错误，通常是主机不允许修改其中某一段。依次删掉 `httpErrors`、`urlCompression` 两段再试，只影响 404 页面样式和压缩。

### 方式 C：对象存储加 CDN

阿里云 OSS、腾讯云 COS 等都可以，各家菜单名称略有不同：

1. 新建存储桶，读写权限选“公共读”。
2. 上传网站文件夹里的**全部内容**，保持目录结构不变，`index.html` 要在最外层。
3. 开启“静态网站托管”：默认首页填 `index.html`，404 页填 `404.html`。有“子目录首页”选项时一并开启。
4. 绑定正式域名并开启 CDN 加速。必须通过自己的域名访问，存储桶自带的域名可能会直接下载网页，而不是打开。
5. 检查 `.glb` 文件的 `Content-Type` 是否为 `model/gltf-binary`，`.webp` 是否为 `image/webp`，不对就在控制台修改。
6. 在 CDN 中开启 Gzip 或“智能压缩”。
7. 以后每次更新文件，都要在 CDN 控制台刷新缓存。

## 5. 切换域名解析并开启 HTTPS

**解析**：在域名服务商处修改记录，一般 10 分钟左右生效，最长可能要一两天。

| 主机记录 | 类型 | 值 |
|---|---|---|
| `@` | A | 服务器 IP |
| `www` | A | 服务器 IP |

使用 CDN 时，改为 CDN 控制台给出的 CNAME 记录。如果新网站仍放在原来的服务器上，不需要改解析。

只修改上面两条。**不要改动 MX 和 TXT 记录**，否则可能影响企业邮箱。

**证书**：服务器的 80 和 443 端口都要在防火墙和云服务商的“安全组”中放行。

- **Nginx**：解析生效后运行下面的命令，它会自动申请证书、修改配置，并把 HTTP 跳转到 HTTPS。国内服务器连不上证书机构时，改在云服务商控制台申请证书，下载 Nginx 格式后按其说明安装。

  ```bash
  sudo apt install -y certbot python3-certbot-nginx
  sudo certbot --nginx -d weilisense.com -d www.weilisense.com --redirect
  ```

- **IIS**：在云服务商控制台申请证书，下载 IIS（`.pfx`）格式并导入服务器，再给站点添加 `https` 绑定、选择该证书。虚拟主机一般在主机控制台上传证书。
- **CDN**：在 CDN 控制台上传或选择证书，并开启“强制跳转 HTTPS”。

记下证书到期时间。控制台申请的证书通常需要手动续期。

## 6. 上线检查

用电脑和手机各检查一遍：

- [ ] `https://weilisense.com/` 能打开，地址栏没有“不安全”提示
- [ ] `http://` 开头的地址会自动跳到 `https://`，`www` 地址也能打开
- [ ] 首页三维机器人能显示，向下滚动时依次展示各部位传感器
- [ ] 产品中心显示全部产品，任意产品页的三维模型可以拖动旋转
- [ ] 导航、天猫旗舰店、电话和邮箱链接正常，微信二维码能扫
- [ ] 打开一个不存在的地址，例如 `https://weilisense.com/abc`，显示“页面未找到”
- [ ] 页脚的 ICP 备案号与该域名的备案号一致

再检查文件类型和压缩：

```bash
curl -sI -H 'Accept-Encoding: gzip' https://weilisense.com/models/humanoid.glb
```

应返回 `200` 和 `Content-Type: model/gltf-binary`。有 `Content-Encoding: gzip` 说明压缩已生效。

确认无误后，在百度搜索资源平台等站长平台提交 `https://weilisense.com/sitemap.xml`。

## 7. 回退

- **Nginx**：用 `ls /var/www/weilisense` 查看历史版本，再把 `current` 指回去：

  ```bash
  sudo ln -sfn /var/www/weilisense/版本文件夹名 /var/www/weilisense/current
  ```

- **IIS 或对象存储**：重新上传第 1 步的备份。
- 如果换了服务器，把域名解析改回原来的记录即可恢复旧网站。

## 8. 以后更新网站

**只更新服务器**：网站维护人员发布新版后，重复第 2、3、4 步。上传时先放图片和 `assets`，最后放网页，可以避免更新过程中页面短暂错乱；方式 A 是整体切换，没有这个问题。

**修改网站内容**：需要源码，请向维力传感索取项目文件夹。电脑上要有 Node.js 22.12 或更高版本。

1. 在项目文件夹运行 `npm ci` 安装依赖。
2. 打开 `tools/site.mjs`，把 `SITE` 改成 `https://weilisense.com/`。改过之后，第 3 步的网址替换就不需要做了。
3. 运行 `npm run dev`，在 <http://localhost:5173/> 预览。
4. 运行 `npm run build`，成品在 `dist` 文件夹，按第 4 步放到服务器。

产品参数、新闻、招聘等内容分别在哪个文件里改，见项目文件夹中的 `README.md`。

不要直接修改本仓库里的网页文件，下次发布时会被覆盖。

## 9. 常见问题

| 现象 | 原因和处理 |
|---|---|
| 首页有文字但没有机器人 | `.glb` 文件返回 404 或类型不对，检查第 4 步的文件类型设置 |
| 双击 `index.html` 打开后没有三维内容 | 浏览器限制，必须通过服务器访问。本机预览可在网站文件夹运行 `python3 -m http.server 8000`，再打开 <http://localhost:8000/> |
| 更新后看到的还是旧内容 | 浏览器强制刷新；用了 CDN 时在控制台刷新缓存 |
| 图片显示不出来 | 上传时漏了 `img` 文件夹，或 Windows 服务器没有设置 `.webp` 类型 |
| 域名打开的是旧网站 | 解析还没生效，或 IIS 里旧站点仍绑定着该域名 |
| 打开提示“未备案”或被拦截 | 域名没有在当前云服务商处接入备案 |
| 微信分享没有图片或仍是旧图 | 确认第 3 步已完成；微信有缓存，过一段时间再试 |
| 国内访问很慢 | 确认解析指向国内服务器或 CDN，而不是 GitHub |
