# VIM一些细碎的东西

1. 防止向VIM从粘贴文本时VIM自动换行导致的错乱问题：

    [vim 粘贴时取消自动换行](http://blog.csdn.net/ganggexiongqi/article/details/8269556)
    
    即，先设置粘贴模式： `:set paste`, 粘贴完后再取消: `:set nopaste`
