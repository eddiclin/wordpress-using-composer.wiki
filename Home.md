以下是基于 `wordpress-using-composer` 创建项目的步骤

1. 下载该仓库代码 [eddiclin/wordpress-using-composer](https://github.com/eddiclin/wordpress-using-composer)
2. 删除目录 `.git`
3. 编辑文件 `composer.json`，加入想要的依赖包，然后 `composer update`
4. 根据需要，编辑文件 `.gitignore`
5. 重新创建 git 仓库，`git init`
6. 根据需要，向目录 `public/wp-content/languages` 加入语言包
7. 复制配置模板文件 `config.sample.php`，命名为 `config-local.php` 或 `config-production.php` （两个文件同时存在时，只会加载 `config-production.php`），做好配置
8. 根据 [`nginx` 配置说明](https://github.com/eddiclin/wordpress-using-composer#nginx的配置)，配置 `nginx`
9. 安装 `WordPress`
10. 安装完成后，登录后台，修改 `siteurl`, `home` 的链接，去掉 path 部分 `/wp`，只留下域名
