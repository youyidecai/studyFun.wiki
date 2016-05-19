参考的网站：http://www.jianshu.com/p/05289a4bc8b2#

已经安装了以下的hexo插件
npm install hexo-generator-index --save

npm install hexo-generator-archive --save

npm install hexo-generator-category --save

npm install hexo-generator-tag --save

npm install hexo-server --save

npm install hexo-deployer-git --save

npm install hexo-deployer-heroku --save

npm install hexo-deployer-rsync --save

npm install hexo-deployer-openshift --save

npm install hexo-renderer-marked@0.2 --save

npm install hexo-renderer-stylus@0.2 --save

npm install hexo-generator-feed@1 --save

npm install hexo-generator-sitemap@1 --save 


能够在bash中成功执行
`hexo server`
命令
进行github的部署
对 _config.yml 进行配置
`deploy: `

  `type: git`

  `repo: `

    `github: https://github.com/youyidecai/youyidecai.github.io`

    `branch: master`

在bash中执行`hexo deploy`命令时出错，错误为：
`On branch master`

`nothing to commit, working directory clean`

`bash: /dev/tty: No such device or address`

`error: failed to execute prompt script (exit code 1)`

`fatal: could not read Username for 'https://github.com': No error`

`FATAL Something's wrong. Maybe you can find the solution here: http://hexo.io/docs/troubleshooting.html`

`Error: bash: /dev/tty: No such device or address`

`error: failed to execute prompt script (exit code 1)`

`fatal: could not read Username for 'https://github.com': No error`

`   at ChildProcess.<anonymous> (E:\adataspace\adataspace\node_modules\hexo-deployer-git\node_modules\hexo-util\lib\spawn.js:37:17)`

`   at emitTwo (events.js:87:13)`

`   at ChildProcess.emit (events.js:172:7)`

`   at ChildProcess.cp.emit (E:\adataspace\adataspace\node_modules\hexo-deployer-git\node_modules\hexo-util\node_modules\cross-spawn\node_modules\cross-spawn-async\lib\enoent.js:37:29)`

`   at maybeClose (internal/child_process.js:827:16)`

`   at Process.ChildProcess._handle.onexit (internal/child_process.js:211:5)`

`FATAL bash: /dev/tty: No such device or address`

`error: failed to execute prompt script (exit code 1)`

`fatal: could not read Username for 'https://github.com': No error`

可能是需要添加域名