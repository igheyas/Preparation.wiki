<img width="1942" height="822" alt="image" src="https://github.com/user-attachments/assets/3ac8749c-2d23-42b6-b915-816e5eb226b0" />
<img width="1646" height="920" alt="image" src="https://github.com/user-attachments/assets/f6418004-8e14-4b59-88a7-723f28f9ed1f" />
<img width="1820" height="846" alt="image" src="https://github.com/user-attachments/assets/f07be300-bd4b-412f-8c64-cfe2465c7174" />
<img width="1808" height="752" alt="image" src="https://github.com/user-attachments/assets/1e3fc230-3272-4b09-b231-b5a27195bd42" />
<img width="1906" height="338" alt="image" src="https://github.com/user-attachments/assets/3cf5ef5a-e39d-4569-8438-a237e12c710f" />
<img width="1326" height="606" alt="image" src="https://github.com/user-attachments/assets/0af675ae-d1f3-43c1-996b-648aa037bc64" />

```bash
git add filename.py

```
<img width="602" height="108" alt="image" src="https://github.com/user-attachments/assets/50dc6ed4-c381-4670-88d9-ab173830cfe4" />

```bash
git add .

```
<img width="1078" height="142" alt="image" src="https://github.com/user-attachments/assets/90552356-1507-4a8a-9866-98c0d5b6a934" />

```python
git commit -m "Added new forecasting algorithm"

```
<img width="1216" height="242" alt="image" src="https://github.com/user-attachments/assets/d50e867b-bdb3-423a-a752-23ec198e625d" />

```python
git push origin main

```
<img width="1474" height="162" alt="image" src="https://github.com/user-attachments/assets/3afda464-4cf0-4812-9836-c49cfac6c899" />

```python
git checkout -b new-feature

```
<img width="1594" height="534" alt="image" src="https://github.com/user-attachments/assets/e97ae8ab-3e10-46ca-8564-5180dfe1418f" />
<img width="1434" height="188" alt="image" src="https://github.com/user-attachments/assets/3ffd991f-0021-4d3d-9f7b-1134033e1c28" />

```python
git checkout -b new-feature

```
<img width="1922" height="1078" alt="image" src="https://github.com/user-attachments/assets/9a4a0c4f-c1e3-475b-a625-2e1175156f76" />
<img width="1882" height="1140" alt="image" src="https://github.com/user-attachments/assets/bd5f9540-33c7-4007-9d5a-e2e13de07b31" />
<img width="1792" height="200" alt="image" src="https://github.com/user-attachments/assets/d1d6cd82-6c3e-4ba3-818a-be3b2dce93e2" />

```bash
git config --global user.name "Your Name"
# (no output)

git config --global user.email "you@example.com"
# (no output)

```
<img width="772" height="168" alt="image" src="https://github.com/user-attachments/assets/fd13fb76-3791-4dcd-b3bb-ec04032da865" />

```bash
git clone https://github.com/yourname/x.git
# Cloning into 'x'...
# remote: Enumerating objects: 42, done.
# remote: Counting objects: 100% (42/42), done.
# Receiving objects: 100% (42/42), done.

cd x
# (no output)

```

<img width="1776" height="536" alt="image" src="https://github.com/user-attachments/assets/d44732ae-bebb-42ae-9b18-19e956be4daa" />

<img width="1518" height="1074" alt="image" src="https://github.com/user-attachments/assets/2e962f80-c476-41d5-9c9f-a94a603f0d26" />

```bash
git add algo_v2.py README.md
# (no output)

git status
# On branch update-algorithm-v2
# Changes to be committed:
#   (use "git restore --staged <file>..." to unstage)
#   deleted:    algo_v1.py
#   new file:   algo_v2.py
#   modified:   README.md

```
<img width="1160" height="314" alt="image" src="https://github.com/user-attachments/assets/9fced220-fc8f-4694-8750-407db0329193" />

```python
git commit -m "Replace algorithm v1 with v2; remove v1 and update README"
# [update-algorithm-v2 3ab4c5d] Replace algorithm v1 with v2; remove v1 and update README
#  2 files changed, 120 insertions(+), 80 deletions(-)
#  create mode 100644 algo_v2.py
#  delete mode 100644 algo_v1.py

```

<img width="964" height="158" alt="image" src="https://github.com/user-attachments/assets/f02e056c-02a7-4a5a-8554-724fe42699c6" />

```bash
git push -u origin update-algorithm-v2
# Enumerating objects: 6, done.
# Counting objects: 100% (6/6), done.
# Delta compression using up to 8 threads
# Writing objects: 100% (4/4), done.
# remote:
# remote: Create a pull request for 'update-algorithm-v2' on GitHub by visiting:
# remote:   https://github.com/yourname/x/pull/new/update-algorithm-v2
# remote:
# To https://github.com/yourname/x.git
#  * [new branch]      update-algorithm-v2 -> update-algorithm-v2
# branch 'update-algorithm-v2' set up to track 'origin/update-algorithm-v2'.

```
<img width="1668" height="400" alt="image" src="https://github.com/user-attachments/assets/e9932299-a87e-4300-a3b0-0c82ae59b97e" />

```python
git checkout main
# Switched to branch 'main'
# Your branch is up to date with 'origin/main'.

git pull
# Updating e12f3ab..3ab4c5d
# Fast-forward
#  algo_v2.py | 120 ++++++++++++++++
#  README.md  |  10 +-
#  2 files changed, 130 insertions(+), ...

git branch -d update-algorithm-v2
# Deleted branch update-algorithm-v2 (was 3ab4c5d).

```
<img width="1506" height="210" alt="image" src="https://github.com/user-attachments/assets/6591a6d3-4e37-4640-8892-9fcd3c40fe7b" />

```bash
# After editing files on 'main':
git add -A
git commit -m "Replace algorithm v1 with v2"
git push origin main

```
<img width="1268" height="266" alt="image" src="https://github.com/user-attachments/assets/e7323144-0b35-453a-bd7d-02a014fbe899" />

```bash
git checkout main
git pull
git tag v1.0
git push origin v1.0
# (now anyone can get the exact v1 by checking out tag v1.0)
```
<img width="1420" height="772" alt="image" src="https://github.com/user-attachments/assets/37540c54-b445-4aa1-9e45-3311fd0b63bb" />
<img width="1770" height="702" alt="image" src="https://github.com/user-attachments/assets/288ebc4c-bba5-41d6-b5d2-453a22df0774" />
<img width="1898" height="912" alt="image" src="https://github.com/user-attachments/assets/06944b44-a31b-427f-867a-d3d6d116a385" />
