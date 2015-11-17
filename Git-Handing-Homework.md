> Author: [Rammus Xu](https://github.com/uunchpgney)

# Github Project Initialization

1. Fork Project到自己的workspace

![fork](https://cloud.githubusercontent.com/assets/4367069/10843651/2725082e-7f35-11e5-986f-9f0bb27a19e6.PNG)

2. 點選branches

![branchs](https://cloud.githubusercontent.com/assets/4367069/10843830/3fca42a8-7f36-11e5-9f26-a19c98460c75.PNG)

3. 刪除master以外的所有branch

![delete_branchs](https://cloud.githubusercontent.com/assets/4367069/10843831/3fe8e0aa-7f36-11e5-88b1-4c775e2b3d58.PNG)

4. 複製git url

![get_ssh](https://cloud.githubusercontent.com/assets/4367069/10843832/3feb78ce-7f36-11e5-9f92-5c559fb5a3b3.PNG)

# Local Operations

> 每次上課前都要做2~4

1.下載Code，Add remote
```
git clone git@github.com:uunchpgney/HelloStudio.git
git remote add upstream git@github.com:SystemProcess/HelloStudio.git
```

2.更新remote
```
git fetch upstream
```

3.拉下最新的教材
```
git checkout -b hw3 remotes/upstream/class3
```

4.更新自己的github repo
-u: push and set-upstream
```
git push -u origin hw3
```
or
```
git push origin hw3
git branch --set-upstream-to=origin/hw3
```

5.做作業...

6.Push Changes
```
git add .
git commit
git push
```

7.切換branch，按下pull request

![hw3](https://cloud.githubusercontent.com/assets/4367069/10844296/5f1d14ac-7f39-11e5-9ce3-21d9ab531401.PNG)

8.選擇push到哪個branch(class3 or class3_hw)

![pr](https://cloud.githubusercontent.com/assets/4367069/10844295/5f1cc70e-7f39-11e5-8864-b546b5c192e3.PNG)


# Others
```
git pull --rebase upstream class3_hw
```