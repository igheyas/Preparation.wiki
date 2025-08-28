# OpenCV
<img width="1532" height="730" alt="image" src="https://github.com/user-attachments/assets/b999f477-a43e-49df-a86b-fd4e93252a7f" />
<img width="1424" height="520" alt="image" src="https://github.com/user-attachments/assets/4734b042-f02f-4bd5-bc06-760dd0df2618" />
<img width="1182" height="852" alt="image" src="https://github.com/user-attachments/assets/4e742863-5625-4410-9cd3-6e0768add484" />
<img width="1272" height="892" alt="image" src="https://github.com/user-attachments/assets/1a83e24f-f78c-4b7d-afad-b1852c91566b" />
<img width="1436" height="420" alt="image" src="https://github.com/user-attachments/assets/efcaf970-cb03-481c-a0d1-bcec93ef6714" />
<img width="1524" height="962" alt="image" src="https://github.com/user-attachments/assets/ea5947b4-2dce-43c9-9579-f4da01bdcc66" />
<img width="1422" height="284" alt="image" src="https://github.com/user-attachments/assets/c54967a2-4e5d-49b5-8344-cee24cb388e9" />

# Data structures in scikit-learn.
<img width="1486" height="422" alt="image" src="https://github.com/user-attachments/assets/28641197-f218-4499-a55f-01915f3ed1dd" />
<img width="1130" height="636" alt="image" src="https://github.com/user-attachments/assets/ed2df7ba-b18d-4aa9-aacd-7c1b0b52b7d9" />

```python
import numpy as np
from sklearn.datasets import load_iris

iris = load_iris()
X = iris.data        # numpy array, shape (150, 4)
y = iris.target      # numpy array, shape (150,)

```
<img width="1246" height="268" alt="image" src="https://github.com/user-attachments/assets/0d451622-6a12-4cfd-801d-d97fcadb12bb" />

```python
print(iris.keys())     # ['data', 'target', 'frame', 'target_names', 'DESCR', 'feature_names']
print(iris.data[:5])   # first 5 samples
print(iris.feature_names)

```

<img width="1522" height="458" alt="image" src="https://github.com/user-attachments/assets/7822bc43-df2f-4f15-8cb7-58de323acb7d" />
<img width="1032" height="410" alt="image" src="https://github.com/user-attachments/assets/10f658d9-3352-4b46-8c32-e516e7341a8e" />
<img width="996" height="218" alt="image" src="https://github.com/user-attachments/assets/97113da0-2b71-49de-9173-704d16278de6" />

```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.svm import SVC

pipe = Pipeline([
    ("scaler", StandardScaler()),
    ("svm", SVC())
])
pipe.fit(X, y)

```
<img width="1074" height="210" alt="image" src="https://github.com/user-attachments/assets/f8780603-62a6-4bc8-88ee-ef7fdbdbd8d4" />

```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)

```
<img width="912" height="220" alt="image" src="https://github.com/user-attachments/assets/f19d79e7-4fdb-468f-9e90-7411169a88a1" />

```python
from sklearn.metrics import accuracy_score
print(accuracy_score(y, pred))

```
<img width="1608" height="898" alt="image" src="https://github.com/user-attachments/assets/948732f7-c06c-44bb-a730-da7129adf79b" />
<img width="852" height="298" alt="image" src="https://github.com/user-attachments/assets/c78c7195-12b5-4dad-8251-63265cc0f6ab" />


# Data structures in TensorFlow
<img width="1418" height="532" alt="image" src="https://github.com/user-attachments/assets/c3de0990-d6e5-48a7-a472-a3740ec2705a" />

```python
import tensorflow as tf

# scalar
a = tf.constant(5)
print(a.shape)   # ()

# vector
b = tf.constant([1, 2, 3])
print(b.shape)   # (3,)

# matrix
c = tf.constant([[1, 2], [3, 4]])
print(c.shape)   # (2, 2)

# 3D tensor
d = tf.ones((3, 4, 2))
print(d.shape)   # (3, 4, 2)

```
<img width="944" height="544" alt="image" src="https://github.com/user-attachments/assets/8ad94826-f1f8-4bae-bb6e-fde1d21541b3" />

```python
W = tf.Variable(tf.random.normal([2, 2]))

```
<img width="1356" height="204" alt="image" src="https://github.com/user-attachments/assets/db1620da-07d2-48d3-8945-d6222c40f777" />

```python
dataset = tf.data.Dataset.from_tensor_slices(([1,2,3], [4,5,6]))
for x, y in dataset:
    print(x.numpy(), y.numpy())

```
<img width="1394" height="526" alt="image" src="https://github.com/user-attachments/assets/4bda44b2-f51f-4cab-bf30-12a6823fe003" />

```python
from tensorflow.keras import layers, models

model = models.Sequential([
    layers.Dense(64, activation='relu'),
    layers.Dense(10, activation='softmax')
])

```
<img width="1168" height="346" alt="image" src="https://github.com/user-attachments/assets/24c7264c-ab6a-4786-9a38-299d42625935" />

<img width="1498" height="686" alt="image" src="https://github.com/user-attachments/assets/23b82507-683f-4ec7-81fe-c7822d6db7c9" />
<img width="1532" height="582" alt="image" src="https://github.com/user-attachments/assets/c1cf849d-cb50-4b36-b175-37bb8a71ef27" />
