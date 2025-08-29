# Applications of Pytorch
<img width="1818" height="982" alt="image" src="https://github.com/user-attachments/assets/77f43027-9d12-4c35-9157-87935b9e63d2" />

# Student: Now if I want to use CNN for computer vision in pytorch what will be the general procedure or step--remember in this chat you will explain everything in simplest way 

<img width="1750" height="758" alt="image" src="https://github.com/user-attachments/assets/4aa5b2f4-c21a-4719-a695-d7d997f648ef" />
<img width="1322" height="708" alt="image" src="https://github.com/user-attachments/assets/ec4439b8-509e-477d-b959-b7990795ae3c" />

<img width="1510" height="838" alt="image" src="https://github.com/user-attachments/assets/903298d1-79e6-4cab-be68-8542bf1eed47" />

<img width="1576" height="328" alt="image" src="https://github.com/user-attachments/assets/ec971dad-629f-426c-8f6a-274d4e257740" />

```python

model = models.resnet18(weights="IMAGENET1K_V1")
model.fc = nn.Linear(model.fc.in_features, num_classes)

loss_fn = nn.CrossEntropyLoss()
opt = optim.Adam(model.parameters(), lr=1e-3)

for epoch in range(E):
    model.train()
    for x, y in train_dl:
        pred = model(x)
        loss = loss_fn(pred, y)
        opt.zero_grad()
        loss.backward()
        opt.step()

    model.eval()
    correct = total = 0
    with torch.no_grad():
        for x, y in val_dl:
            pred = model(x)
            correct += (pred.argmax(1) == y).sum().item()
            total   += y.size(0)
    print("val acc:", correct/total)

```
<img width="1780" height="630" alt="image" src="https://github.com/user-attachments/assets/e3bd17d6-8580-4ad6-b634-d01dca70c44e" />

# Application of Tensorflow
<img width="1888" height="966" alt="image" src="https://github.com/user-attachments/assets/56952c97-4fd9-4261-a58e-84fa7be807ff" />
<img width="1748" height="410" alt="image" src="https://github.com/user-attachments/assets/dc12f118-3181-43ea-a961-66a62b02cd66" />
<img width="1460" height="358" alt="image" src="https://github.com/user-attachments/assets/c24f9463-0d0f-4613-9096-19593471b9a8" />

```python
import tensorflow as tf
from tensorflow.keras import layers, models

```
<img width="1262" height="532" alt="image" src="https://github.com/user-attachments/assets/f0d90008-d166-495d-a906-943c228dd36c" />
<img width="1290" height="554" alt="image" src="https://github.com/user-attachments/assets/c258c5f8-468e-4213-8928-9cd122803d68" />
```python
model = models.Sequential([
    layers.Conv2D(32, (3,3), activation='relu', input_shape=(64,64,3)),
    layers.MaxPooling2D(2,2),
    layers.Conv2D(64, (3,3), activation='relu'),
    layers.MaxPooling2D(2,2),
    layers.Flatten(),
    layers.Dense(128, activation='relu'),
    layers.Dense(num_classes, activation='softmax')
])

```
<img width="1372" height="442" alt="image" src="https://github.com/user-attachments/assets/caad6a2b-c764-45ec-b255-f584abed2bcf" />

```python
model.compile(optimizer='adam',
              loss='sparse_categorical_crossentropy',
              metrics=['accuracy'])

```
<img width="1142" height="926" alt="image" src="https://github.com/user-attachments/assets/a6a7f09f-63db-47e3-8718-6cbcf4744300" />
<img width="2112" height="1048" alt="image" src="https://github.com/user-attachments/assets/2bbd1c0e-970f-4c9e-be39-d7f1f28723c0" />
