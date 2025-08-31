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
<img width="1892" height="1048" alt="image" src="https://github.com/user-attachments/assets/e79a35a3-b5b3-46d3-bc5b-df13e0ec3267" />
<img width="1892" height="1048" alt="image" src="https://github.com/user-attachments/assets/0ac76b05-0a13-4813-82dd-5b973acde073" />
<img width="1942" height="1068" alt="image" src="https://github.com/user-attachments/assets/691f3725-de3b-4f07-9223-3405b6c73b62" />
<img width="1942" height="1010" alt="image" src="https://github.com/user-attachments/assets/42674fcc-439c-4c0c-9546-f94e2390f2bc" />
<img width="1686" height="1042" alt="image" src="https://github.com/user-attachments/assets/517392a1-24eb-4a1d-aee8-a492d5789186" />
<img width="1890" height="1080" alt="image" src="https://github.com/user-attachments/assets/a3f97af3-b5bf-45d1-b26e-3302f73694db" />
<img width="1882" height="896" alt="image" src="https://github.com/user-attachments/assets/abea8a1b-8327-4317-bed9-6dbfafcf313b" />
<img width="1382" height="826" alt="image" src="https://github.com/user-attachments/assets/4516ade3-bfb5-4ec0-8c25-3c4a2a53efc5" />
<img width="1444" height="794" alt="image" src="https://github.com/user-attachments/assets/7807fbdc-a753-4f42-9fa4-6e77e3920fa8" />
<img width="1514" height="350" alt="image" src="https://github.com/user-attachments/assets/de734cbc-8784-4953-8e1c-f111222924a8" />
<img width="1706" height="1172" alt="image" src="https://github.com/user-attachments/assets/88fe9956-5f74-47d9-acf3-c493d27f001e" />
<img width="1716" height="902" alt="image" src="https://github.com/user-attachments/assets/dfd6fcf8-b955-49c0-9c80-3b1c8c9cca07" />
<img width="1710" height="760" alt="image" src="https://github.com/user-attachments/assets/fd75ed2d-d1af-4616-b782-a8db711e9f88" />
<img width="1806" height="546" alt="image" src="https://github.com/user-attachments/assets/99d94b3e-cab7-482a-85d3-7822f2eadce6" />
<img width="1796" height="598" alt="image" src="https://github.com/user-attachments/assets/d7ed1b02-0fa0-411d-8946-62754887e9ea" />

# Ubuntu
<img width="1840" height="800" alt="image" src="https://github.com/user-attachments/assets/81cb4aa5-a871-406d-9147-ec1482f7566a" />
<img width="1394" height="1074" alt="image" src="https://github.com/user-attachments/assets/70c1c6c4-1e64-492e-89e8-042ea858fffe" />
<img width="1458" height="998" alt="image" src="https://github.com/user-attachments/assets/0978fada-ae79-4eb4-8867-57a1a78c3ff0" />
<img width="2016" height="1118" alt="image" src="https://github.com/user-attachments/assets/85010d0b-d3ec-494e-9151-a6bada5ad946" />
<img width="1920" height="838" alt="image" src="https://github.com/user-attachments/assets/c24fbada-6b89-468f-84df-29732980e94c" />
<img width="1864" height="798" alt="image" src="https://github.com/user-attachments/assets/8dadb4b0-d5b7-4cbf-88e4-38c663341c20" />
<img width="1902" height="830" alt="image" src="https://github.com/user-attachments/assets/ea5d76c3-7068-4b3e-934c-8a3c2a408ff3" />
<img width="1938" height="1080" alt="image" src="https://github.com/user-attachments/assets/80180ab2-37cf-4bd8-a02b-a2bd32fb13e5" />
<img width="1932" height="1094" alt="image" src="https://github.com/user-attachments/assets/e17b672f-e4db-467c-9dc9-d9e59e08eb8a" />
<img width="1674" height="498" alt="image" src="https://github.com/user-attachments/assets/d61fa3ca-1611-43c8-b917-f9854c51f6c5" />
<img width="1452" height="970" alt="image" src="https://github.com/user-attachments/assets/7e3bf960-0dda-4fdd-a5e1-15915591e4e5" />
<img width="1836" height="1090" alt="image" src="https://github.com/user-attachments/assets/5665532d-1371-42b7-9e60-6bcde6f8ea0f" />
<img width="1734" height="1112" alt="image" src="https://github.com/user-attachments/assets/bdd7aa9e-f481-4324-acdf-c573c15f9eab" />
<img width="1360" height="606" alt="image" src="https://github.com/user-attachments/assets/fec5261a-6181-4197-9705-732fe9b937a5" />
<img width="1844" height="660" alt="image" src="https://github.com/user-attachments/assets/247dad3b-afb8-41ec-b7bf-b53cec7b70bb" />
<img width="1962" height="954" alt="image" src="https://github.com/user-attachments/assets/fabfd1fb-25a2-47b6-b727-923065524568" />
<img width="1370" height="570" alt="image" src="https://github.com/user-attachments/assets/2252f91b-8837-4375-9598-31cf490740aa" />
<img width="1920" height="944" alt="image" src="https://github.com/user-attachments/assets/f06c11af-605f-48f6-a2d0-45f8649efd60" />
