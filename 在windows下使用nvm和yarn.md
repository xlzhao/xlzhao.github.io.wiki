1. 配置 yarn 可执行目录 bin
yarn config set prefix <目录>
2. 配置 yarn 全局安装目录
yarn config set global-folder <目录>
因为 global-folder 的配置目前不支持，所以需要去 .yarnrc 文件中做进一步修改
在 .yarnrc 文件中添加下面配置
--global-folder <目录>
3. 配置 yarn 缓存目录
yarn config set cache-folder <目录>