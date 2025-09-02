<img width="1954" height="1052" alt="image" src="https://github.com/user-attachments/assets/f8395a7d-4bfa-4f68-b630-76831bbabaab" />
<img width="1532" height="712" alt="image" src="https://github.com/user-attachments/assets/bec975af-a67c-4d97-82f6-17038ac4f3d7" />

```python

# Use Python image from Docker Hub
FROM python:3.9  

# Set working directory inside container
WORKDIR /app  

# Copy requirements (dependencies) into container
COPY requirements.txt .  

# Install dependencies
RUN pip install -r requirements.txt  

# Copy the rest of the code
COPY . .  

# Command to run the program
CMD ["python", "app.py"]

```
<img width="986" height="522" alt="image" src="https://github.com/user-attachments/assets/22035b0a-02e2-4ba5-b7d0-16744c209c2e" />
<img width="1378" height="598" alt="image" src="https://github.com/user-attachments/assets/04036822-c22e-43b4-9a55-b29990a70809" />
<img width="1862" height="746" alt="image" src="https://github.com/user-attachments/assets/4fbef859-d4ea-4c6a-9f12-61ac7f316b23" />
<img width="1826" height="898" alt="image" src="https://github.com/user-attachments/assets/c32eb011-5cff-4bf3-b979-ec84d780bf9d" />
<img width="1770" height="1136" alt="image" src="https://github.com/user-attachments/assets/f162b26b-4bc6-4749-98cd-146b36a6b734" />
<img width="1460" height="884" alt="image" src="https://github.com/user-attachments/assets/41286f95-7f28-475e-afb6-65ab3c0a7b67" />
<img width="1712" height="370" alt="image" src="https://github.com/user-attachments/assets/62e1d799-89fd-44f1-bca4-fa2b9cb21e4f" />
<img width="1544" height="762" alt="image" src="https://github.com/user-attachments/assets/c5b2c61d-a207-49e2-944d-aaa39369894d" />
<img width="1614" height="372" alt="image" src="https://github.com/user-attachments/assets/8cd858f3-5eb8-4515-8961-2fcee6897419" />

```python
# Start from a Python base image
FROM python:3.9

# Set working directory inside the container
WORKDIR /app

# Copy all files from current folder into container
COPY . .

# Command to run when container starts
CMD ["python", "hello.py"]

```



<img width="1126" height="800" alt="image" src="https://github.com/user-attachments/assets/13615819-2ed2-462d-b075-f4a3976de925" />

<img width="1808" height="934" alt="image" src="https://github.com/user-attachments/assets/2ab079e8-59b3-4f4a-ad2f-16340e4d8760" />
<img width="1826" height="1084" alt="image" src="https://github.com/user-attachments/assets/f71677f3-856f-4c62-a7a0-0d9aa6b2dcc6" />


---
---
<img width="1848" height="1078" alt="image" src="https://github.com/user-attachments/assets/00e77e69-ca1d-4320-b73c-83bf33a696db" />
<img width="1760" height="576" alt="image" src="https://github.com/user-attachments/assets/f0b53415-0848-4965-939d-2dd8918c966a" />
<img width="1762" height="636" alt="image" src="https://github.com/user-attachments/assets/36bcc175-fefe-43c8-a1a6-49da40214707" />
<img width="1906" height="960" alt="image" src="https://github.com/user-attachments/assets/d89be21b-6494-40e8-9058-52486f81608c" />

---
<img width="1786" height="822" alt="image" src="https://github.com/user-attachments/assets/f9bdc329-0b73-47a2-be8f-5b12ec40832b" />
<img width="1914" height="654" alt="image" src="https://github.com/user-attachments/assets/bf19e233-a2aa-43aa-a844-f85d1304dc5d" />

---
<img width="1882" height="850" alt="image" src="https://github.com/user-attachments/assets/b08ca1c9-636d-48ec-bfcf-638e4954ee12" />
<img width="1752" height="498" alt="image" src="https://github.com/user-attachments/assets/ecd9bf7c-dfdd-4c27-abf0-a9adb8aee09e" />
<img width="1848" height="1004" alt="image" src="https://github.com/user-attachments/assets/cdaffe13-0bad-4bf2-b387-b547417e3786" />
