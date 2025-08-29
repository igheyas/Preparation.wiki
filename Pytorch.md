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

