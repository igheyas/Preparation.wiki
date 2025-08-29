<img width="1764" height="420" alt="image" src="https://github.com/user-attachments/assets/28bd11d5-9d43-4a32-a7d0-f4a761103c9d" />
<img width="1772" height="906" alt="image" src="https://github.com/user-attachments/assets/91ddc40e-2b4f-48e5-aece-131449c7bedc" />
<img width="1416" height="810" alt="image" src="https://github.com/user-attachments/assets/fb3421c3-ca10-4708-81cf-99d9a9f48300" />
<img width="1476" height="952" alt="image" src="https://github.com/user-attachments/assets/28684177-0551-4a30-a164-9cba5d6927e6" />
<img width="1642" height="954" alt="image" src="https://github.com/user-attachments/assets/0fc52377-6ebc-497e-a4c1-d7ba32863d90" />
<img width="1386" height="756" alt="image" src="https://github.com/user-attachments/assets/696aec1e-f437-4540-8da7-68a69f2fdbda" />
<img width="1760" height="650" alt="image" src="https://github.com/user-attachments/assets/e26da876-d751-4766-849a-679797e52cb5" />

# Student: To implement CNN in openCV, it gets the buildingblock of openCV--right?
<img width="1846" height="714" alt="image" src="https://github.com/user-attachments/assets/2907d7f5-83d6-4ced-b770-2a7dbb2d61a6" />
<img width="1554" height="1030" alt="image" src="https://github.com/user-attachments/assets/d13de5d4-09d8-4b94-b1fd-cd0b3cb4d9d8" />
<img width="1776" height="644" alt="image" src="https://github.com/user-attachments/assets/992d0938-b94a-4e50-8fc2-58fbca030ed5" />
<img width="1752" height="614" alt="image" src="https://github.com/user-attachments/assets/969359b2-42b1-4d65-b2fe-2379372911f3" />

# it seems like BGR and RGB both have same colour palette--what is the difference--does it stores coloured images in tensors
<img width="1806" height="1024" alt="image" src="https://github.com/user-attachments/assets/2ba36b8a-4212-4e12-ba4e-65882b9c4158" />
<img width="1588" height="946" alt="image" src="https://github.com/user-attachments/assets/d682e34d-a405-453c-afbe-ee6816779f29" />
<img width="1824" height="926" alt="image" src="https://github.com/user-attachments/assets/098ad728-7bcb-48db-8a69-9ca78f50a8b9" />
<img width="1936" height="912" alt="image" src="https://github.com/user-attachments/assets/b85f2103-dac7-4c2e-9172-56a45088870b" />
<img width="1866" height="858" alt="image" src="https://github.com/user-attachments/assets/26408448-9153-4b2b-9fcc-4d7166f1c798" />
<img width="1916" height="994" alt="image" src="https://github.com/user-attachments/assets/9ba1bd60-5924-40ad-b041-24753b0ff40e" />
<img width="1466" height="302" alt="image" src="https://github.com/user-attachments/assets/310205dc-be38-4d76-8a93-342f8c744ed8" />

```python
import cv2
import numpy as np

# make a black image
mask = np.zeros((200, 200), dtype="uint8")

# draw a white circle as object mask
cv2.circle(mask, (100, 100), 50, 255, -1)

cv2.imshow("Mask", mask)   # white circle = object
cv2.waitKey(0)

```
<img width="1798" height="526" alt="image" src="https://github.com/user-attachments/assets/d77ccc89-0ce1-4060-a387-3a2a864b6b10" />

# Camera Calibration
<img width="1844" height="918" alt="image" src="https://github.com/user-attachments/assets/bcb8c878-9af4-4df4-8b88-4b922544938e" />
<img width="1348" height="492" alt="image" src="https://github.com/user-attachments/assets/080a599a-3bbd-4d12-9787-043dd2b87576" />
<img width="1866" height="858" alt="image" src="https://github.com/user-attachments/assets/8e2aa0e8-6acc-4596-b503-f0e7a9dd5ca0" />

# Example in OpenCV

```python
import cv2
import numpy as np

# Chessboard size
pattern_size = (9, 6)
obj_points = []  # 3D points in real world
img_points = []  # 2D points in image

# Suppose we capture images of chessboard
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
ret, corners = cv2.findChessboardCorners(gray, pattern_size)

if ret:
    img_points.append(corners)
    # add corresponding 3D points for the chessboard
    objp = np.zeros((np.prod(pattern_size), 3), np.float32)
    objp[:,:2] = np.indices(pattern_size).T.reshape(-1, 2)
    obj_points.append(objp)

# Once enough images are collected:
ret, mtx, dist, rvecs, tvecs = cv2.calibrateCamera(obj_points, img_points, gray.shape[::-1], None, None)

```
<img width="1848" height="836" alt="image" src="https://github.com/user-attachments/assets/a13f4ea1-c1a7-47fd-ae8c-0def6fc89b5d" />

# Applications of OpenCV
<img width="1834" height="1044" alt="image" src="https://github.com/user-attachments/assets/caccf63a-ef14-482e-a2c1-3afeecef9c43" />
<img width="1726" height="812" alt="image" src="https://github.com/user-attachments/assets/ab3fcaab-b97a-4823-b8f7-f9396f663dd5" />
<img width="1270" height="836" alt="image" src="https://github.com/user-attachments/assets/aeaf3da1-f1dc-4aa0-ac5d-1c7e8e6a8bbd" />
<img width="1254" height="716" alt="image" src="https://github.com/user-attachments/assets/7070ebe7-9563-4e3b-8c95-fb8d663cd059" />
<img width="1164" height="812" alt="image" src="https://github.com/user-attachments/assets/8fed5f83-f121-4470-99ef-60edbdfecb90" />
<img width="1780" height="770" alt="image" src="https://github.com/user-attachments/assets/518906c5-b80e-4758-b283-b9f75ae2ae4a" />

