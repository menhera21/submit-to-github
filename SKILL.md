---
name: submit-to-github
description: 自动将当前项目提交到 GitHub（自动创建仓库）。适用于用户说“提交到 GitHub”、“推送到远程”、“上传仓库”等。
---

# 自动提交项目到 GitHub

1. **获取 PAT**  
   提示用户：*“请提供你的 GitHub Personal Access Token（需要 `repo` 权限）：”*  
   存入变量 `TOKEN`。

2. **本地信息**  
   - 仓库名 = 当前文件夹名  
   - 用户名 = `git config user.name`（若推送失败再提示输入正确的 GitHub 用户名）

3. **提交**  
   ```bash
   git init
   git add -A
   git commit -m "Initial commit" --allow-empty
   ```

4. **创建仓库（已存在则跳过）**  
   ```bash
   curl -s -u "$USER:$TOKEN" https://api.github.com/user/repos \
        -d "{\"name\":\"$REPO\", \"private\":false}"
   ```

5. **推送**  
   ```bash
   git push "https://$USER:$TOKEN@github.com/$USER/$REPO.git" HEAD:main
   # 失败则再试 HEAD:master
   ```

6. **输出**  
   显示 `https://github.com/$USER/$REPO`