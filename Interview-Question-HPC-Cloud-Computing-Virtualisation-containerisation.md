<img width="1900" height="152" alt="image" src="https://github.com/user-attachments/assets/d9f3b7ab-2138-4edd-a379-fa23852c57a2" />
<img width="1896" height="1034" alt="image" src="https://github.com/user-attachments/assets/defd24a6-971b-41df-a550-1023e9d8d1d9" />
<img width="1672" height="598" alt="image" src="https://github.com/user-attachments/assets/04214312-7ea3-4cc6-a6c2-f16a41d6e452" />
<img width="1876" height="926" alt="image" src="https://github.com/user-attachments/assets/ea712ce8-721b-4507-8aef-96d09bcb5448" />
<img width="1854" height="686" alt="image" src="https://github.com/user-attachments/assets/adec190f-ab4f-4f8e-88cf-56fb0e00cc71" />
<img width="1974" height="722" alt="image" src="https://github.com/user-attachments/assets/87f25d3a-98a5-465d-a319-41cfdc9eb7eb" />
<img width="1886" height="836" alt="image" src="https://github.com/user-attachments/assets/4a3d7c91-7951-4802-8ff7-c245701323a0" />
<img width="1912" height="788" alt="image" src="https://github.com/user-attachments/assets/2313a710-2d71-4f72-b2eb-94ab62b44f67" />
<img width="1814" height="1078" alt="image" src="https://github.com/user-attachments/assets/9f140847-1888-4702-9d07-699f4d0f1427" />
<img width="1788" height="934" alt="image" src="https://github.com/user-attachments/assets/6971d2e9-6f46-4332-9d87-bfc111760404" />
<img width="1354" height="800" alt="image" src="https://github.com/user-attachments/assets/26390e0d-ce47-40df-aa44-695375c25521" />
<img width="1896" height="638" alt="image" src="https://github.com/user-attachments/assets/ad2f3043-6382-4fad-af7d-a5cf97f75975" />
<img width="1912" height="894" alt="image" src="https://github.com/user-attachments/assets/9207209d-0500-46e1-9836-a8ed97ab2356" />
<img width="1796" height="734" alt="image" src="https://github.com/user-attachments/assets/38be57e0-b272-47cd-9ba1-dccb394cb2f1" />
<img width="1798" height="470" alt="image" src="https://github.com/user-attachments/assets/9b910a3c-b5f4-46f5-872e-b5c64175f787" />
<img width="1964" height="922" alt="image" src="https://github.com/user-attachments/assets/ce62316b-6b1d-46e7-bb8c-1b7c275e87f5" />
<img width="1716" height="844" alt="image" src="https://github.com/user-attachments/assets/0f112c9f-87f3-4251-a5d2-38cf539d6121" />
<img width="1846" height="606" alt="image" src="https://github.com/user-attachments/assets/cfb665a6-7f08-4782-a092-8331cfc6bb17" />
<img width="1828" height="1068" alt="image" src="https://github.com/user-attachments/assets/f0eef46c-9c00-42fd-bcdb-411144d25945" />

# 🔹 Example (SLURM script)

```bash
#!/bin/bash
#SBATCH --job-name=myjob       # Job name
#SBATCH --nodes=1              # Number of nodes
#SBATCH --ntasks=4             # Number of CPU cores
#SBATCH --gres=gpu:1           # Request 1 GPU
#SBATCH --time=02:00:00        # Time limit (2 hours)
#SBATCH --mem=16GB             # Memory
#SBATCH --output=output.log    # Output file

module load python/3.9
source ~/venv/bin/activate     # Activate Python virtual env

python myscript.py --epochs 50 --lr 0.001

```

<img width="1806" height="856" alt="image" src="https://github.com/user-attachments/assets/4d7a44ba-5223-45a9-8ca5-495f808a6c2a" />

<img width="1820" height="810" alt="image" src="https://github.com/user-attachments/assets/95818da2-d8b4-4e3c-a998-5525ab245f70" />

```bash
#!/bin/bash
echo "Hello, world!"

```
🔹 Batch

In HPC, “batch” means jobs are run in batch mode — you submit them to a scheduler (like SLURM or PBS), and they run later in a queue.

A batch script is just a Bash (or similar shell) script with extra scheduler directives at the top that tell the system what resources you want.

Example (SLURM):

```bash
#!/bin/bash
#SBATCH --job-name=testjob
#SBATCH --time=01:00:00
python myscript.py

```
<img width="1738" height="880" alt="image" src="https://github.com/user-attachments/assets/6efaf2e2-7c93-480c-889b-936e79b582dc" />

<img width="1910" height="1034" alt="image" src="https://github.com/user-attachments/assets/313be77e-6f89-477e-b425-db944e4e354d" />
<img width="1736" height="566" alt="image" src="https://github.com/user-attachments/assets/e61bac2d-77ea-4d0f-a02a-2a9b6085dd56" />
<img width="1830" height="814" alt="image" src="https://github.com/user-attachments/assets/e1492dfe-c4a6-4e20-ad52-2da7868f4adc" />
<img width="1790" height="1136" alt="image" src="https://github.com/user-attachments/assets/3e73c3bf-043c-4ec0-a8d2-bb0bc0f2d389" />
<img width="1878" height="1004" alt="image" src="https://github.com/user-attachments/assets/ccab32b2-ab5d-4af0-b5fd-feaf2353e65e" />
<img width="1770" height="606" alt="image" src="https://github.com/user-attachments/assets/0846128c-f2e2-4b1e-9f62-e2407deb6057" />
<img width="1918" height="660" alt="image" src="https://github.com/user-attachments/assets/c0b1f689-ae9e-41b7-a73d-ec6657c02d55" />
<img width="1908" height="628" alt="image" src="https://github.com/user-attachments/assets/08a2d6ce-3339-4dbd-bb7b-3392b4ddc0d5" />
<img width="1886" height="738" alt="image" src="https://github.com/user-attachments/assets/9eba93e9-ef1d-4389-a2f2-e9a92002564a" />
<img width="1828" height="752" alt="image" src="https://github.com/user-attachments/assets/3ac1eeae-fc32-46cb-aa32-8cde2ec592b7" />

<img width="2030" height="600" alt="image" src="https://github.com/user-attachments/assets/412c0824-c40e-4739-8c1e-f2190f176fe9" />

<img width="1730" height="628" alt="image" src="https://github.com/user-attachments/assets/8d478905-21c0-4ec0-a75d-712eeee1195c" />
<img width="1872" height="832" alt="image" src="https://github.com/user-attachments/assets/4b45cde2-a2a1-4b33-b3ad-c1dcdc1d9f7d" />
<img width="1846" height="676" alt="image" src="https://github.com/user-attachments/assets/7a9bd620-df42-4f6d-ad32-786ba839749a" />
<img width="1976" height="1038" alt="image" src="https://github.com/user-attachments/assets/c8bacf72-d8e9-485d-a6d5-fccaa3f8b20e" />
<img width="1784" height="568" alt="image" src="https://github.com/user-attachments/assets/d98c51c2-fe9a-4504-8a74-3a5bb541e26e" />
<img width="1738" height="902" alt="image" src="https://github.com/user-attachments/assets/44a700a6-5787-4912-8cab-c797d8a01b64" />
<img width="1914" height="1120" alt="image" src="https://github.com/user-attachments/assets/f1933301-8924-442d-b437-9ff56ec7d578" />
<img width="1976" height="780" alt="image" src="https://github.com/user-attachments/assets/0cdd3b81-8e8b-4cf3-9cf2-4a814d4436ae" />
<img width="1814" height="738" alt="image" src="https://github.com/user-attachments/assets/a5143c27-2fa4-4c88-8a74-ddafe433bd6f" />
<img width="1756" height="700" alt="image" src="https://github.com/user-attachments/assets/267e2962-5322-406a-b09b-9f87ad70664d" />
<img width="1812" height="892" alt="image" src="https://github.com/user-attachments/assets/706c8af8-a518-459f-b914-157505bdef02" />
<img width="1862" height="768" alt="image" src="https://github.com/user-attachments/assets/b70e4a26-f7a6-4235-8afa-7ed591cd7d82" />
<img width="1894" height="654" alt="image" src="https://github.com/user-attachments/assets/93da368d-e6c9-438f-83db-83604a7d0795" />
<img width="1848" height="856" alt="image" src="https://github.com/user-attachments/assets/a461d24e-b805-4416-b54b-f1ba00ebd7e8" />
<img width="1854" height="962" alt="image" src="https://github.com/user-attachments/assets/f488d0da-7902-43c4-9eb2-66976770f928" />
<img width="1772" height="1014" alt="image" src="https://github.com/user-attachments/assets/6dad30cf-8b0d-4cb1-9d98-f8da65a7fd2e" />
<img width="1784" height="546" alt="image" src="https://github.com/user-attachments/assets/603efdde-1f84-4dff-b194-3606dfd0924c" />
<img width="1992" height="646" alt="image" src="https://github.com/user-attachments/assets/dd78db93-a4ed-4587-a1a5-172eed391c27" />
<img width="1816" height="802" alt="image" src="https://github.com/user-attachments/assets/da740726-fb96-4c11-915e-91e6d13a6e15" />
<img width="1798" height="668" alt="image" src="https://github.com/user-attachments/assets/dddbf9a8-b27e-4768-b2cc-4f4d5ddedac2" />
<img width="1770" height="646" alt="image" src="https://github.com/user-attachments/assets/21add4e8-6833-4a0e-8ec8-7b03091ec36e" />
<img width="1926" height="968" alt="image" src="https://github.com/user-attachments/assets/8c133a2f-abe7-42f9-882e-06170e93013b" />
<img width="1718" height="660" alt="image" src="https://github.com/user-attachments/assets/a36219e7-4166-4522-b65e-3d14eb5b1949" />
<img width="1696" height="984" alt="image" src="https://github.com/user-attachments/assets/be233abf-c916-42e7-8e1d-86c53aa3ab13" />
