> Author: [Rammus Xu](https://github.com/uunchpgney)

1. 先刪除所有branch

2. add remote
```
git remote add upstream git@github.com:SystemProcess/HelloStudio.git
```

3. 拉下最新的base code
```
git checkout -b hw3 remotes/upstream/class3
```

4. push 到自己的github repo
```
git push origin hw3
```