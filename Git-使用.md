_官方文档地址：https://git-scm.com/docs_

# rebase变基
## 常用句式1
> ```shell
> git rebase master
> git rebase master topic #'git rebase master; git checkout topic'的缩写
> 执行前：
>           A---B---C topic
>          /
>     D---E---F---G master
> 结果：
>                   A'--B'--C' topic
>                  /
>     D---E---F---G master
> ```
## 常用句式2
> ```shell
> git rebase --onto master topicA topicB
> 执行前：
> 
>                             H---I---J topicB
>                            /
>                   E---F---G  topicA
>                  /
>     A---B---C---D  master
> 
> 结果：
> 
>                  H'--I'--J'  topicB
>                 /
>                 | E---F---G  topicA
>                 |/
>     A---B---C---D  master
> ```
## 不常用句式3
> ```shell
> git rebase --onto topicA~5 topicA~3 topicA
> 执行前：
>     E---F---G---H---I---J  topicA
> 结果：
>     E---H'---I'---J'  topicA
> ```
