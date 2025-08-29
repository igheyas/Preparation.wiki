<img width="1844" height="974" alt="image" src="https://github.com/user-attachments/assets/390e538a-e8b5-435d-9811-ab1667db8532" />
<img width="1878" height="974" alt="image" src="https://github.com/user-attachments/assets/12345d13-acfb-4b63-8602-aa230af262b6" />
<img width="1790" height="398" alt="image" src="https://github.com/user-attachments/assets/3cc4072a-a23e-4d1c-a225-64abf6767b2a" />

## Student: Excellent! Now transformer block consists of multi-head self attention layer and feedforward networks--right?

## Teacher C
<img width="1884" height="784" alt="image" src="https://github.com/user-attachments/assets/e2652861-f061-49c9-a00a-a717d74cf378" />
<img width="1772" height="674" alt="image" src="https://github.com/user-attachments/assets/3eae2533-b261-44cc-9094-a6563c3e9540" />

## Student: transformer finds which could be the potential next tokens based on the existing tokens--right? So what FFN does in LLM---does it make the final decision about next possible tokens based on the prediction from multi-head self attention layer?

## Teacher C:
<img width="1676" height="996" alt="image" src="https://github.com/user-attachments/assets/1c6f0e70-185d-4895-a5ec-0a7afdbd29c4" />
<img width="1814" height="1032" alt="image" src="https://github.com/user-attachments/assets/059d8fac-6221-414b-8a40-9a7c285c5447" />
<img width="1782" height="570" alt="image" src="https://github.com/user-attachments/assets/4d04257b-adb9-4355-a299-9e313e630f11" />
<img width="1712" height="878" alt="image" src="https://github.com/user-attachments/assets/3e9ce502-e3dd-4c46-abeb-34c7be039723" />
<img width="1832" height="756" alt="image" src="https://github.com/user-attachments/assets/ce5c42e8-f4d0-48e5-b1f7-3fcef6d89604" />
<img width="1922" height="666" alt="image" src="https://github.com/user-attachments/assets/7b134b85-6475-4b6e-add5-190b5badc4d6" />

## Student: ok now explain the steps of implementing LLM in pytorch
## Teacher C
<img width="1790" height="1028" alt="image" src="https://github.com/user-attachments/assets/2539d710-d4a1-440c-a5e0-43aebd4b37ec" />

```python
import torch
from transformers import AutoTokenizer, AutoModelForCausalLM, DataCollatorForLanguageModeling

tokenizer = AutoTokenizer.from_pretrained("gpt2")
model     = AutoModelForCausalLM.from_pretrained("gpt2")
collator  = DataCollatorForLanguageModeling(tokenizer, mlm=False)

texts = ["your training text here ...", "more lines ..."]
enc = tokenizer(texts, return_tensors="pt", padding=True, truncation=True)
loader = [(enc["input_ids"], enc["attention_mask"])]

opt = torch.optim.AdamW(model.parameters(), lr=5e-5)
model.train()
for input_ids, attn in loader:
    out  = model(input_ids=input_ids, attention_mask=attn, labels=input_ids)
    loss = out.loss
    opt.zero_grad()
    loss.backward()
    opt.step()

model.eval()
prompt = tokenizer("Hello", return_tensors="pt")
gen_ids = model.generate(**prompt, max_length=30, do_sample=True, top_p=0.9)
print(tokenizer.decode(gen_ids[0], skip_special_tokens=True))

```
<img width="1896" height="1012" alt="image" src="https://github.com/user-attachments/assets/c6f85ab8-37c6-4318-a82c-0170955c635f" />

```python
import torch, torch.nn as nn, math

class MiniGPT(nn.Module):
    def __init__(self, vocab_size, d_model=256, n_heads=4, n_layers=4, max_len=256):
        super().__init__()
        self.tok = nn.Embedding(vocab_size, d_model)
        self.pos = nn.Embedding(max_len, d_model)
        layer = nn.TransformerEncoderLayer(d_model, n_heads, dim_feedforward=4*d_model, batch_first=True)
        self.enc = nn.TransformerEncoder(layer, num_layers=n_layers)
        self.lm_head = nn.Linear(d_model, vocab_size)

    def forward(self, x):
        B, T = x.size()
        pos = torch.arange(T, device=x.device).unsqueeze(0)
        h = self.tok(x) + self.pos(pos)
        # causal mask: block attention to future tokens
        mask = torch.triu(torch.ones(T, T, device=x.device), diagonal=1).bool()
        h = self.enc(h, mask)  # (B,T,d_model)
        return self.lm_head(h) # logits

# ---- training idea ----
# inputs: shape [B, T], targets: same tokens shifted by 1
vocab_size = 30000
model = MiniGPT(vocab_size)
opt = torch.optim.AdamW(model.parameters(), lr=3e-4)
loss_fn = nn.CrossEntropyLoss()

x = torch.randint(0, vocab_size, (8, 128))  # toy batch
y = x[:, 1:].contiguous()                    # next-token targets
inp = x[:, :-1]                              # inputs aligned to targets

logits = model(inp)                          # [B, T-1, vocab]
loss = loss_fn(logits.reshape(-1, vocab_size), y.reshape(-1))
loss.backward(); opt.step(); opt.zero_grad()

```
<img width="1388" height="554" alt="image" src="https://github.com/user-attachments/assets/fb5a11fd-b6a9-4e30-8ffc-9c923c8ac906" />
<img width="1986" height="962" alt="image" src="https://github.com/user-attachments/assets/c423ae99-15cb-4f18-9abb-da500d80ca64" />

## Student: what is padding and masks in LLM--explain in easy term

## Teacher C

<img width="1734" height="894" alt="image" src="https://github.com/user-attachments/assets/cfc22928-0e92-47f2-86cb-3bb878889d1c" />

<img width="1702" height="702" alt="image" src="https://github.com/user-attachments/assets/10c3b3d9-db7d-4cca-a03f-6283af93bfc5" />

<img width="1792" height="724" alt="image" src="https://github.com/user-attachments/assets/0b498a7e-dcb0-429a-9188-ad8b1dc4cd0d" />
<img width="1872" height="574" alt="image" src="https://github.com/user-attachments/assets/ac2f71c3-1975-4d1a-a256-7ac69a408ea9" />
<img width="1514" height="628" alt="image" src="https://github.com/user-attachments/assets/0df4bd05-37f7-4624-b868-aaadbe5f3f2d" />
<img width="1236" height="726" alt="image" src="https://github.com/user-attachments/assets/d79a9a52-1670-4951-8af0-b84798789dc5" />
<img width="1900" height="896" alt="image" src="https://github.com/user-attachments/assets/e4057006-e639-48f3-b9fa-31d1f26729b9" />
<img width="1856" height="846" alt="image" src="https://github.com/user-attachments/assets/ee52dc93-0736-4883-9fcb-7c12d22b4c05" />
<img width="1624" height="564" alt="image" src="https://github.com/user-attachments/assets/2b06c364-ac30-4fd4-9572-9496dbf23aec" />
<img width="1858" height="884" alt="image" src="https://github.com/user-attachments/assets/e43f396b-9a43-434a-a074-bd46f772055a" />

## Student: what is encoder only LLM? explain the major features of BERT?

## Teacher C:
<img width="1742" height="736" alt="image" src="https://github.com/user-attachments/assets/ca969204-fabd-4396-a7a5-7657de2c3911" />
<img width="1738" height="824" alt="image" src="https://github.com/user-attachments/assets/dc01285b-7056-498b-9308-e57b91941f3b" />
<img width="1652" height="576" alt="image" src="https://github.com/user-attachments/assets/ab04d252-7b8b-4319-88c3-ea3ff193e064" />
<img width="1790" height="852" alt="image" src="https://github.com/user-attachments/assets/c0d420f1-2282-44fb-9bd8-6ebb9c69c40c" />

## Student :Now explain decoder only LLM model? explain the characteristic feature of GPT 4?

## Teacher C
<img width="1638" height="702" alt="image" src="https://github.com/user-attachments/assets/e7f1d364-04e9-4a2c-8396-66a9a23dacaa" />
<img width="1822" height="990" alt="image" src="https://github.com/user-attachments/assets/db803c20-f1d7-4a94-ae75-6809d3651ec4" />
<img width="1752" height="354" alt="image" src="https://github.com/user-attachments/assets/e03c81fc-7d94-4b41-a5a3-f82ce582fa51" />
<img width="1894" height="538" alt="image" src="https://github.com/user-attachments/assets/96b0b4eb-f345-4510-a3fc-5a860c4ce397" />

## Student: Now explain Encoder–Decoder LLM Models (Text-to-Text)? Explain the characteristics of T5 and BART
## Teacher C
<img width="1662" height="574" alt="image" src="https://github.com/user-attachments/assets/81392263-1773-47ee-b860-d7314244d7ff" />

<img width="1904" height="966" alt="image" src="https://github.com/user-attachments/assets/0446221b-9ed9-41e4-a142-af2d390da843" />
<img width="1696" height="904" alt="image" src="https://github.com/user-attachments/assets/a8b45e91-28d8-42f8-94d8-7e4dc942d332" />
<img width="1740" height="542" alt="image" src="https://github.com/user-attachments/assets/113c33de-8f0a-4cfd-bdb1-40dc348b9a11" />
