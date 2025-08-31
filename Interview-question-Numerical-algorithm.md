<img width="1842" height="704" alt="image" src="https://github.com/user-attachments/assets/e6c965a7-6948-4717-a212-a0aec7357ea4" />
<img width="1792" height="932" alt="image" src="https://github.com/user-attachments/assets/4f27245b-cade-4242-99c9-4cf9e239407d" />
<img width="1806" height="924" alt="image" src="https://github.com/user-attachments/assets/a968ca2a-e222-4703-8f48-f29850fb1da3" />

<img width="1710" height="542" alt="image" src="https://github.com/user-attachments/assets/cada5cf5-a13a-4d7a-8d94-716f361174c7" />

## Student: Neural networks, evolutionary computation (e.g. particle swarm optimization)--are these numerical methods/algorithms?
<img width="1696" height="836" alt="image" src="https://github.com/user-attachments/assets/bf747e38-f624-4718-9c2b-7bc3939e39fe" />
<img width="1630" height="512" alt="image" src="https://github.com/user-attachments/assets/18f70692-b371-4168-afc0-2f01b1d65017" />
<img width="1926" height="884" alt="image" src="https://github.com/user-attachments/assets/18f1aec8-d781-4bfe-8549-b9129c7dc510" />
<img width="1268" height="362" alt="image" src="https://github.com/user-attachments/assets/dcccf26a-8e8d-4bec-92be-02897650b7e4" />
<img width="1868" height="1024" alt="image" src="https://github.com/user-attachments/assets/5d4b05e0-1154-4ebc-8ef5-e199c23cdf4e" />
<img width="1768" height="588" alt="image" src="https://github.com/user-attachments/assets/6033764d-f343-469e-ba4b-6a2eb6bc8731" />
<img width="1866" height="648" alt="image" src="https://github.com/user-attachments/assets/bd6f962c-e621-43a3-b94b-ed80a7d02734" />
<img width="1926" height="690" alt="image" src="https://github.com/user-attachments/assets/068d682c-a281-4fb9-b513-5fa7c65bf8f2" />
<img width="1782" height="536" alt="image" src="https://github.com/user-attachments/assets/aaa8da35-8b3f-444e-bb27-03a40f1acc14" />
<img width="1724" height="1052" alt="image" src="https://github.com/user-attachments/assets/6b79b2d7-c075-4f77-b283-785078068a83" />
<img width="1848" height="914" alt="image" src="https://github.com/user-attachments/assets/bf973513-842d-4aa8-945c-79d30f13070a" />
<img width="1950" height="902" alt="image" src="https://github.com/user-attachments/assets/734ced2f-bbb6-47c9-b001-42653962fc7a" />
<img width="1864" height="672" alt="image" src="https://github.com/user-attachments/assets/2cf45e9d-c20e-4757-b255-8e576d36837e" />
<img width="1784" height="924" alt="image" src="https://github.com/user-attachments/assets/287488d9-5ebd-4a74-8da9-48212251a5ae" />

<img width="1822" height="704" alt="image" src="https://github.com/user-attachments/assets/808f3247-c8c7-411a-9f43-3626313219af" />
<img width="1810" height="804" alt="image" src="https://github.com/user-attachments/assets/ae85fbb9-0f0d-4b7c-91bc-b4b7db57a5aa" />
<img width="1814" height="668" alt="image" src="https://github.com/user-attachments/assets/5d3d3733-4588-42cc-9d0c-3d6a45e6b46b" />

# explain the stochastic gradient descent algorithm and gradient descent algorithm step by step
<img width="1460" height="728" alt="image" src="https://github.com/user-attachments/assets/647e1e1b-4a58-4334-95ca-fa5b96b70898" />
<img width="1372" height="968" alt="image" src="https://github.com/user-attachments/assets/686a2ca3-6291-4b9a-8837-af6304431d0d" />

# Pseudocode
```python
theta = init()
for epoch in range(E):
    y_hat = model(X, theta)            # all data
    loss  = L(y_hat, y)                # all data
    grad  = dL_dtheta(X, y, theta)     # all data
    theta = theta - eta * grad

```
<img width="1504" height="942" alt="image" src="https://github.com/user-attachments/assets/9f9c2a07-7703-489e-8895-b898ad02fcf1" />
<img width="1270" height="386" alt="image" src="https://github.com/user-attachments/assets/dc4b8f07-37c2-406a-8c66-1c853b0fe2e1" />

```python
theta = init()
for epoch in range(E):
    shuffle(data)
    for (x_i, y_i) in data:
        y_hat = model(x_i, theta)
        loss  = L(y_hat, y_i)
        grad  = dL_dtheta(x_i, y_i, theta)
        theta = theta - eta * grad

```
<img width="1320" height="666" alt="image" src="https://github.com/user-attachments/assets/98ebf32b-0518-4f1e-b2e1-6ed5aaa5609e" />
<img width="1718" height="882" alt="image" src="https://github.com/user-attachments/assets/2bddb358-24d0-4e11-968b-de035475c921" />

## Student: what is difference between backpropagation algorithm and stochastic gradient descent algorithms--are they same?
<img width="1686" height="868" alt="image" src="https://github.com/user-attachments/assets/f5563e19-61a1-4d3f-9eaf-3fef280cd8fe" />
<img width="1562" height="696" alt="image" src="https://github.com/user-attachments/assets/0991c9a1-57ce-43d5-8a68-7a2fe91f2bd5" />
<img width="1760" height="994" alt="image" src="https://github.com/user-attachments/assets/8931a971-3197-40ca-aefe-2cda79293a01" />

## Student: can you explain backpropagation algorithm step by step
<img width="1756" height="1002" alt="image" src="https://github.com/user-attachments/assets/dfe50acb-f918-463d-a0a5-04bec43c3621" />
<img width="1650" height="768" alt="image" src="https://github.com/user-attachments/assets/1ab9d76b-8e48-4e5d-a737-c6ae8149e5a8" />
<img width="1582" height="868" alt="image" src="https://github.com/user-attachments/assets/6351286f-c616-421c-b7e2-4d982b0ad8f5" />

```python
# forward
A = [X]           # A[0] = X
Z = []
for l in 1..L:
    z = W[l] @ A[l-1] + b[l]
    a = f[l](z)
    Z.append(z); A.append(a)
loss = L(A[L], Y)

# backward
delta = dL_dA(A[L], Y) * fprime[L](Z[L-1])   # or (A[L]-Y) for softmax-CE
dW[L] = delta @ A[L-1].T
db[L] = delta.sum(axis=1, keepdims=True)

for l in L-1..1:
    delta = (W[l+1].T @ delta) * fprime[l](Z[l-1])
    dW[l] = delta @ A[l-1].T
    db[l] = delta.sum(axis=1, keepdims=True)

# optimizer step (e.g., SGD)
for l in 1..L:
    W[l] -= eta * dW[l]
    b[l] -= eta * db[l]

```
<img width="1756" height="648" alt="image" src="https://github.com/user-attachments/assets/211ca3db-1562-4cca-bd85-c9fe4332c092" />

# are backpropagation and SGD neumerical algorithm? Is MCMC, Expectation maximisation algorithms are numerical methods?
<img width="1730" height="658" alt="image" src="https://github.com/user-attachments/assets/e9ae6b5c-6987-4015-87d0-0e5f65022d6d" />
<img width="1680" height="1038" alt="image" src="https://github.com/user-attachments/assets/40fac1e4-bd98-4a0b-9bf7-9f20a6f56138" />
<img width="1936" height="1100" alt="image" src="https://github.com/user-attachments/assets/a3e17bde-95e0-4cde-9068-8225a3705e08" />
<img width="1884" height="396" alt="image" src="https://github.com/user-attachments/assets/0b07897b-1d60-4089-8e12-a162bf6f8831" />

# can MCMC be used to approximate multivariate joint distribution?
<img width="1674" height="656" alt="image" src="https://github.com/user-attachments/assets/d3608578-bb9a-4bcf-af24-ea6deff159a7" />
<img width="1710" height="610" alt="image" src="https://github.com/user-attachments/assets/bfe3ec8c-9796-4040-a7e6-45005a414cc5" />
<img width="1884" height="938" alt="image" src="https://github.com/user-attachments/assets/0ff5ea46-c43f-46a5-9570-f6a50c0079e7" />

# how gibbs sampling works--explain step by step
<img width="1636" height="1000" alt="image" src="https://github.com/user-attachments/assets/1daf01f8-c9a5-45a3-b22d-ec919994f198" />
<img width="1562" height="740" alt="image" src="https://github.com/user-attachments/assets/16c0977b-5735-46c0-8601-170c102b7b1f" />

```python
# Initialize all variables
for t in 1 to N_iterations:
    for each variable i:
        sample x_i from P(x_i | all other current variable values)
        update x_i in the state
# After burn-in, collect samples

```
# New Start
<img width="1586" height="378" alt="image" src="https://github.com/user-attachments/assets/33d3f941-cf1c-4f95-be8b-264c86fea276" />

# can you explain Metropolis–Hastings algorithm step by step in easy way
<img width="1736" height="860" alt="image" src="https://github.com/user-attachments/assets/ac31fd02-481c-433c-9b94-43c17e599ae1" />
<img width="1670" height="618" alt="image" src="https://github.com/user-attachments/assets/13ecac14-a849-4cce-8e78-4b285d1b5319" />
<img width="1680" height="832" alt="image" src="https://github.com/user-attachments/assets/11eb3210-c269-49d3-97d1-401094c5ca2a" />

# can you explain expectation maximisation algorithm step by step in easy way
<img width="1634" height="790" alt="image" src="https://github.com/user-attachments/assets/733dd630-3065-4a3c-a676-2418b18380fb" />
<img width="1732" height="778" alt="image" src="https://github.com/user-attachments/assets/3726ac7b-51cd-4b53-838e-e0983a7a6058" />
<img width="1640" height="928" alt="image" src="https://github.com/user-attachments/assets/540f1da0-dd8d-4556-affb-ebd5a4d1b0f2" />

# is game theory a numerical algorithm?
<img width="1780" height="552" alt="image" src="https://github.com/user-attachments/assets/402da28a-76f7-407a-a43e-e1f6e0fd033d" />
<img width="1746" height="628" alt="image" src="https://github.com/user-attachments/assets/e0fdaf48-38bc-4b83-8b36-ba7e5ec1a688" />
<img width="1772" height="780" alt="image" src="https://github.com/user-attachments/assets/1bfffeed-85bc-428e-b8ae-4d131e1d91c9" />

# is game theory a numerical algorithm?
<img width="1836" height="566" alt="image" src="https://github.com/user-attachments/assets/548f73bd-241d-4ef3-9216-790ce09c667a" />
<img width="1936" height="950" alt="image" src="https://github.com/user-attachments/assets/66e8df4f-b890-44da-9990-e738f7af723c" />
<img width="1876" height="636" alt="image" src="https://github.com/user-attachments/assets/31d9b4f7-5e20-4b7f-bbd0-7428a9b7ee3e" />


