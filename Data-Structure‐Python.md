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


# Data structures in Keras.
<img width="1408" height="544" alt="image" src="https://github.com/user-attachments/assets/004d27e0-02ca-4f79-bee9-46846ed1c7bc" />

```python
import tensorflow as tf
x = tf.constant([[1, 2], [3, 4]])
print(type(x))  # <class 'tensorflow.python.framework.ops.EagerTensor'>

```
<img width="1106" height="496" alt="image" src="https://github.com/user-attachments/assets/d2debdfd-ef21-4800-9d2b-38560dda09cd" />

```python
from tensorflow.keras import layers
dense = layers.Dense(10, activation="relu")

```
<img width="1176" height="398" alt="image" src="https://github.com/user-attachments/assets/dc69031d-399c-4e57-b890-428c73b0e935" />

```python
from tensorflow.keras import models, layers

model = models.Sequential([
    layers.Dense(64, activation='relu'),
    layers.Dense(10, activation='softmax')
])

```
<img width="1140" height="166" alt="image" src="https://github.com/user-attachments/assets/bd53051f-24cb-43e2-b1aa-6b1e9acd33d6" />

```python
from tensorflow.keras import optimizers
opt = optimizers.Adam(learning_rate=0.001)

```
(e) Loss Functions & Metrics

Encapsulated as objects or functions.

Define how performance is measured and optimized.

```python
from tensorflow.keras import losses, metrics
loss_fn = losses.CategoricalCrossentropy()
metric = metrics.Accuracy()

```

<img width="1324" height="1000" alt="image" src="https://github.com/user-attachments/assets/c17c5b67-cb55-4e95-8914-577c85fd8076" />
<img width="1526" height="870" alt="image" src="https://github.com/user-attachments/assets/494effe6-e7bb-4738-8894-469ff207b93c" />
<img width="1658" height="542" alt="image" src="https://github.com/user-attachments/assets/ecd7faa6-d180-4250-b837-56c8bcce514c" />

# Data structures in PyTorch
<img width="1508" height="514" alt="image" src="https://github.com/user-attachments/assets/cccc3a3f-9d7e-4e00-80ca-d0615c4eba0b" />

```python
import torch

# scalar
a = torch.tensor(5)
print(a.shape)   # torch.Size([])

# vector
b = torch.tensor([1, 2, 3])
print(b.shape)   # torch.Size([3])

# matrix
c = torch.tensor([[1, 2], [3, 4]])
print(c.shape)   # torch.Size([2, 2])

```
<img width="1366" height="548" alt="image" src="https://github.com/user-attachments/assets/716258ac-79f5-44d1-9457-11e16307eb0e" />

```python
x = torch.tensor([2.0, 3.0], requires_grad=True)

```
<img width="976" height="258" alt="image" src="https://github.com/user-attachments/assets/2c057532-c48f-470e-8fa8-b53d22c1d33e" />

```python
from torch.utils.data import Dataset

class MyDataset(Dataset):
    def __init__(self, data, labels):
        self.data = data
        self.labels = labels
    def __len__(self):
        return len(self.data)
    def __getitem__(self, idx):
        return self.data[idx], self.labels[idx]

```
<img width="1188" height="154" alt="image" src="https://github.com/user-attachments/assets/139fa923-7383-4191-8ee4-78b1c11272d4" />

```python
from torch.utils.data import DataLoader
loader = DataLoader(MyDataset(torch.arange(10), torch.arange(10)), batch_size=2, shuffle=True)

for batch in loader:
    print(batch)

```
<img width="982" height="194" alt="image" src="https://github.com/user-attachments/assets/0f37a46a-f1fd-474e-9254-cc1ebc42d22f" />

```python
<img width="982" height="194" alt="image" src="https://github.com/user-attachments/assets/b896b485-4101-4977-9685-e95b5c8a00d6" />

```
<img width="1298" height="466" alt="image" src="https://github.com/user-attachments/assets/ce64fa0d-7a47-4f5b-9b6f-d825937508c7" />

```python
import torch.optim as optim
optimizer = optim.SGD(model.parameters(), lr=0.01)

```

<img width="1026" height="246" alt="image" src="https://github.com/user-attachments/assets/d6d9740f-89aa-425a-984c-9fb6f26c91c0" />

```python
criterion = nn.CrossEntropyLoss()

```

<img width="1368" height="200" alt="image" src="https://github.com/user-attachments/assets/ec8a6539-56b7-4a3b-b14d-0f59b6765d5b" />

```python
x = torch.tensor(2.0, requires_grad=True)
y = x**2 + 3*x
y.backward()
print(x.grad)   # derivative: dy/dx = 2x + 3 = 7

```
<img width="1556" height="912" alt="image" src="https://github.com/user-attachments/assets/5843d295-86b1-4c95-b46c-efd3aa99b084" />

<img width="1520" height="514" alt="image" src="https://github.com/user-attachments/assets/eca698a5-30af-4f70-b2b4-02a315748382" />
