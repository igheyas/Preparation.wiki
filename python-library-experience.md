# Scikit-Learn
<img width="1684" height="828" alt="image" src="https://github.com/user-attachments/assets/267881e4-a7f8-4808-9fcb-0a100e35f507" />
<img width="1814" height="960" alt="image" src="https://github.com/user-attachments/assets/31164e5c-f55c-4b8c-8b64-dca5581a424e" />
<img width="1080" height="454" alt="image" src="https://github.com/user-attachments/assets/f26dd80d-5fd2-4755-bd3e-04659f80a47a" />
<img width="1854" height="1066" alt="image" src="https://github.com/user-attachments/assets/c55e410c-54da-45c1-9a5a-e00789e108ff" />
<img width="1854" height="1066" alt="image" src="https://github.com/user-attachments/assets/88bbcfbe-ef7c-48c3-84cd-b72f403d3594" />

# TensorFlow
<img width="1952" height="854" alt="image" src="https://github.com/user-attachments/assets/a09d6fc1-2557-4464-a563-93a2da1fb5c0" />
<img width="1836" height="914" alt="image" src="https://github.com/user-attachments/assets/a085f0b5-e788-4243-bab7-6541f91e41d1" />
<img width="1436" height="692" alt="image" src="https://github.com/user-attachments/assets/afe5f1b8-2a03-4ee5-b873-a5e6af0a1fc4" />
<img width="1404" height="992" alt="image" src="https://github.com/user-attachments/assets/c561f0f3-1ffe-4106-b393-875e12e1143b" />
<img width="1880" height="996" alt="image" src="https://github.com/user-attachments/assets/f9a32c17-fa3a-4dd2-8cec-a91e43cebd85" />
<img width="1832" height="1146" alt="image" src="https://github.com/user-attachments/assets/1eba3816-17f4-41f6-af90-44bbb67bfb85" />
<img width="1774" height="868" alt="image" src="https://github.com/user-attachments/assets/fd2639cf-c12b-45b6-83c7-09161e6d17db" />
<img width="1830" height="600" alt="image" src="https://github.com/user-attachments/assets/ddb04e98-8988-4fbe-85a4-3738cc14b607" />
# TensorFlow & Keras; PyTorch & Hugging Face
<img width="1752" height="882" alt="image" src="https://github.com/user-attachments/assets/c834504d-59cc-4208-a0bd-c11b1ad2778c" />
<img width="1764" height="588" alt="image" src="https://github.com/user-attachments/assets/f6b2721c-548d-4095-beae-534e7225066c" />
<img width="1716" height="736" alt="image" src="https://github.com/user-attachments/assets/f87b2354-741e-4de0-8ac4-5282b2c66204" />
<img width="1782" height="976" alt="image" src="https://github.com/user-attachments/assets/6bcc9e05-d195-4436-91ef-e8a79f89d219" />
<img width="1846" height="1008" alt="image" src="https://github.com/user-attachments/assets/90d03749-ad1e-444e-8eb0-64f5e9ee1055" />
<img width="1494" height="918" alt="image" src="https://github.com/user-attachments/assets/5647825b-a2c1-49ca-8ad5-b841312a5b10" />
<img width="1834" height="480" alt="image" src="https://github.com/user-attachments/assets/6f1b93b9-42bb-4bb8-b252-3cafc374bcd0" />

# PyTorch
<img width="1860" height="922" alt="image" src="https://github.com/user-attachments/assets/8a12f50b-c0b5-460e-a339-2cd19a93b2b7" />
<img width="1702" height="1002" alt="image" src="https://github.com/user-attachments/assets/0689a90c-5399-4098-976c-70336100a86b" />
<img width="1180" height="416" alt="image" src="https://github.com/user-attachments/assets/898cda5e-bdf4-4c32-b5c5-82c1718fbae5" />
<img width="1346" height="648" alt="image" src="https://github.com/user-attachments/assets/9a36d166-ace2-4a54-a7c5-0b63468f1cf2" />

```python
import torch
import torch.nn as nn
import torch.optim as optim

# Define model
class SimpleNN(nn.Module):
    def __init__(self):
        super(SimpleNN, self).__init__()
        self.fc1 = nn.Linear(10, 5)   # fully connected layer
        self.fc2 = nn.Linear(5, 1)

    def forward(self, x):
        x = torch.relu(self.fc1(x))
        x = self.fc2(x)
        return x

# Build, loss, optimizer
model = SimpleNN()
criterion = nn.MSELoss()
optimizer = optim.Adam(model.parameters(), lr=0.01)

```
<img width="1904" height="944" alt="image" src="https://github.com/user-attachments/assets/c438f4c6-d1cd-4b6a-bfdf-d9bf48935267" />

# OpenCV
<img width="1742" height="978" alt="image" src="https://github.com/user-attachments/assets/1a3b1f5c-e683-4665-a615-ce5b0f6f74ad" />

<img width="1624" height="790" alt="image" src="https://github.com/user-attachments/assets/7cb73628-3a1c-4e4e-a927-67de8f0400c3" />
<img width="1206" height="560" alt="image" src="https://github.com/user-attachments/assets/19f21fc8-1012-4770-9ee4-d73dbfbf3c36" />
<img width="1766" height="574" alt="image" src="https://github.com/user-attachments/assets/85367a35-28d1-4d61-8ed1-fd9886d79390" />
<img width="1592" height="548" alt="image" src="https://github.com/user-attachments/assets/332888cb-05a4-44b8-add7-5f14d9695357" />
<img width="1468" height="866" alt="image" src="https://github.com/user-attachments/assets/709db663-41a6-4440-8421-286471f8318c" />
<img width="1774" height="746" alt="image" src="https://github.com/user-attachments/assets/ff0aba8e-a69c-4254-bd79-105f0652bb2d" />

# Numpy
<img width="1798" height="894" alt="image" src="https://github.com/user-attachments/assets/8b6f3d15-28b0-44a7-aa5c-b5212a51cea8" />
<img width="1778" height="514" alt="image" src="https://github.com/user-attachments/assets/f2fb14b4-b1e4-47ae-9d58-8728399461ea" />

# Pandas
<img width="1254" height="716" alt="image" src="https://github.com/user-attachments/assets/848ab6f0-b93e-4e7c-aeec-45a26ba52cb4" />
<img width="1784" height="1064" alt="image" src="https://github.com/user-attachments/assets/4d8cf7ce-40e3-4cd7-8cca-e9219d9a3b4b" />
<img width="1900" height="892" alt="image" src="https://github.com/user-attachments/assets/a3e4c1d9-5117-48ec-961a-52b8e44b35bc" />
<img width="1236" height="550" alt="image" src="https://github.com/user-attachments/assets/140d139c-2b71-4270-9fb6-fc2a40bef988" />
<img width="1744" height="692" alt="image" src="https://github.com/user-attachments/assets/94a55062-bcfa-43f0-a85a-544d9dffa412" />
<img width="1666" height="400" alt="image" src="https://github.com/user-attachments/assets/670cdc37-4ddb-4b76-a74e-fa3d2c1e65f9" />
<img width="1698" height="756" alt="image" src="https://github.com/user-attachments/assets/1e792cd1-77e2-4786-a04a-6c89679d62c5" />
<img width="1868" height="996" alt="image" src="https://github.com/user-attachments/assets/f56abd12-0d35-4ebb-bf34-05f0a4f046ec" />
