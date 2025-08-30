## Interview question: Knowledge of technologies and their respective strengths and weaknesses for the development of data handling and data-backed applications

# Final Version

Spoken Version

“Our forecasting approach is a wavelet-enhanced CNN ensemble. We actually use a pair of ensembles: one learns to predict the conditional mean, and the other learns to predict the conditional residuals. At the first level, we take the original demand series, decompose it with wavelets, and reconstruct separate series at each resolution level. This gives us a multivariate time series, which we normalize and then cut into 2D tensors that look like small images. These tensors are the inputs for the CNNs in both ensembles. At the following levels, we repeat the same process, but now the inputs are created from the predicted residuals of the second ensemble at the previous level. The conditional means from all levels are summed to give the final mean forecast, and the residuals predicted by the last CNN in the second ensemble are squared to give the conditional variance of the forecast. In this way, the mean path progressively refines the demand forecast, while the residual path refines the error structure, giving us both accurate predictions and reliable uncertainty estimates.”

# Other versions
<img width="1870" height="982" alt="image" src="https://github.com/user-attachments/assets/7cff6c2b-87f4-4983-9278-e72fac6a9590" />

<img width="1704" height="490" alt="image" src="https://github.com/user-attachments/assets/b46d4fe5-ea7b-437c-a5f7-77530d550806" />
<img width="1826" height="852" alt="image" src="https://github.com/user-attachments/assets/312e3761-5bd9-460e-905f-d98773d46394" />
<img width="1826" height="686" alt="image" src="https://github.com/user-attachments/assets/f2ad8779-1509-46cf-8101-851cb94ee99d" />
<img width="1856" height="1006" alt="image" src="https://github.com/user-attachments/assets/7d8fc997-def3-4782-ae53-abe53446089a" />
<img width="1792" height="944" alt="image" src="https://github.com/user-attachments/assets/141a92b4-2ef1-4f74-a081-f8519d9b1925" />
<img width="1734" height="564" alt="image" src="https://github.com/user-attachments/assets/c2e1f529-ce0f-4976-b146-a89958d3a772" />
<img width="1912" height="904" alt="image" src="https://github.com/user-attachments/assets/83a81b4c-b604-4b18-b238-3f7453e690e5" />
<img width="1968" height="1086" alt="image" src="https://github.com/user-attachments/assets/3a581d87-c484-40bc-9bfb-ff71c2bae066" />
<img width="1924" height="738" alt="image" src="https://github.com/user-attachments/assets/a92a9232-042a-4fb9-9beb-a18961d0c921" />
<img width="1794" height="900" alt="image" src="https://github.com/user-attachments/assets/4725e3b7-aa35-476a-b741-693ddab72e55" />
<img width="1920" height="876" alt="image" src="https://github.com/user-attachments/assets/0b38c25f-c53a-49a2-b7c2-01491bc849b9" />
<img width="1900" height="958" alt="image" src="https://github.com/user-attachments/assets/3499e5c2-b1c9-4d32-9623-6c1ec261d5a5" />
<img width="1786" height="884" alt="image" src="https://github.com/user-attachments/assets/b6619c8e-9b1a-406b-bc2e-6f5e91fd91e2" />
<img width="1732" height="1084" alt="image" src="https://github.com/user-attachments/assets/c261ead5-91df-4141-84c0-55f3cd97c3c0" />
<img width="1746" height="368" alt="image" src="https://github.com/user-attachments/assets/5d3080ac-516e-46ee-bbf4-33c651b973a0" />
<img width="1742" height="1010" alt="image" src="https://github.com/user-attachments/assets/6cdc23ea-ce5e-4d5d-8d2c-bb0ac2fd7cf2" />
<img width="1760" height="860" alt="image" src="https://github.com/user-attachments/assets/c05ef3f6-2097-4d3b-9dd0-6bc50b5869d5" />
<img width="1886" height="974" alt="image" src="https://github.com/user-attachments/assets/26c1c8e5-ce59-4d24-968b-e7c416debb26" />
<img width="1860" height="806" alt="image" src="https://github.com/user-attachments/assets/d708fba0-751f-4bed-ab49-e8866dda2335" />
<img width="2022" height="840" alt="image" src="https://github.com/user-attachments/assets/db63d6c1-f86a-4bbc-9cfc-1cb5b95f1553" />
<img width="1700" height="896" alt="image" src="https://github.com/user-attachments/assets/a3613d4a-bbb3-4e8a-9f05-ffb9710c205a" />
<img width="1778" height="902" alt="image" src="https://github.com/user-attachments/assets/54211c2a-44de-44b8-877c-c67eae641c43" />
<img width="1824" height="780" alt="image" src="https://github.com/user-attachments/assets/b3574576-0a22-43d7-ae44-52e952e376eb" />
<img width="1792" height="418" alt="image" src="https://github.com/user-attachments/assets/1d21ce7a-37ec-431a-b5f7-36a332f9a722" />
<img width="1894" height="684" alt="image" src="https://github.com/user-attachments/assets/fd6622b5-1453-4701-8b6c-783bbd1c1074" />
<img width="1836" height="788" alt="image" src="https://github.com/user-attachments/assets/adf00ef2-1201-4af3-9766-7c1400b84516" />
<img width="1748" height="740" alt="image" src="https://github.com/user-attachments/assets/f90a03e2-da50-4247-b59f-065690bf8930" />
<img width="1764" height="948" alt="image" src="https://github.com/user-attachments/assets/d567039a-a60a-4c09-a26a-c3d71844545e" />
<img width="1600" height="782" alt="image" src="https://github.com/user-attachments/assets/85c0ee2f-4d99-4a88-b7b2-860f07baf330" />
<img width="1756" height="352" alt="image" src="https://github.com/user-attachments/assets/7a5e240c-61da-4d03-898e-c30a5ac69344" />
<img width="1878" height="502" alt="image" src="https://github.com/user-attachments/assets/f26112e1-b620-427e-bbda-d8e4d3c36ab6" />
<img width="1478" height="654" alt="image" src="https://github.com/user-attachments/assets/1b328bed-1b00-4650-a879-59db18866e5b" />
<img width="1786" height="846" alt="image" src="https://github.com/user-attachments/assets/da2d4c7f-af82-474b-9102-f5f9b987dc7f" />
<img width="1794" height="392" alt="image" src="https://github.com/user-attachments/assets/046a18a6-2d83-40ff-b72b-8d41dd290a89" />
<img width="1890" height="990" alt="image" src="https://github.com/user-attachments/assets/085c73ab-ed21-4fab-9646-afb87b39b468" />
<img width="1726" height="622" alt="image" src="https://github.com/user-attachments/assets/2988f79b-622d-468c-849a-daa7b89688d4" />
<img width="1812" height="498" alt="image" src="https://github.com/user-attachments/assets/7d467fec-8c15-4a45-8c2b-c89b80d32c40" />
<img width="1812" height="514" alt="image" src="https://github.com/user-attachments/assets/27085e39-7894-46c2-8828-fda0d4f5e49d" />
<img width="1832" height="694" alt="image" src="https://github.com/user-attachments/assets/b61f3ed7-6538-4d24-ba7d-cd2efc505885" />
<img width="1780" height="700" alt="image" src="https://github.com/user-attachments/assets/a940a5dc-7b98-4910-bb42-f979a2f599e1" />
<img width="1750" height="670" alt="image" src="https://github.com/user-attachments/assets/ddbc6329-c491-4b49-ae43-6018b73596fc" />
<img width="1848" height="554" alt="image" src="https://github.com/user-attachments/assets/4da48c3c-58b5-484b-a17e-7d365cd2aabc" />
<img width="1778" height="476" alt="image" src="https://github.com/user-attachments/assets/ca2c4f0e-71a6-42c7-9af4-ded01b1c8589" />

Response:
Revised Paragraph

“In my research on demand forecasting, I critically evaluated the strengths and weaknesses of different algorithms. Convolutional Neural Networks (CNNs) are strong at recognizing spatial or local patterns, but they are less effective at capturing long-term temporal dependencies. Long Short-Term Memory (LSTM) networks, by contrast, are well-suited for temporal sequence modeling and long-term memory, but they often suffer from high computational cost and can overfit when handling highly non-stationary data. To overcome these challenges, I developed a hybrid approach: first applying wavelet decomposition to transform a non-stationary univariate demand series into multiple stationary-like component series, and then using a CNN ensemble to efficiently capture scale-specific spatial patterns within each component. To compensate for CNN’s lack of long-term memory, I incorporated sequential residual learning, inspired by LSTM’s ability to refine temporal dependencies over time. This hybrid framework leverages the strengths of CNNs (spatial feature extraction, efficiency) and the strengths of LSTMs (temporal dependency modeling), while mitigating their weaknesses, resulting in more accurate and robust demand forecasts than either model alone.”

### Student: Can you whole procedure forecasting procedure in simple way so that I can discuss this 
<img width="1786" height="660" alt="image" src="https://github.com/user-attachments/assets/3f045fa7-da96-448d-b304-ca701fe4807b" />
<img width="1752" height="870" alt="image" src="https://github.com/user-attachments/assets/c6406c16-b789-4144-98be-a39965255f7f" />
<img width="1606" height="938" alt="image" src="https://github.com/user-attachments/assets/717ccf34-833a-4fdb-99df-aa624dae7331" />
<img width="1924" height="564" alt="image" src="https://github.com/user-attachments/assets/cf7a3b0c-fcc1-4b07-bca7-b5fc39cae392" />


### Student: just one thing if we have a series with positive and negatives values we still can perform wavelet decomposition-right? I might normalised the value at every level--no time to check now

<img width="1788" height="666" alt="image" src="https://github.com/user-attachments/assets/f9b2c0ce-8ccb-422e-9af6-2f128926b80f" />
<img width="1804" height="962" alt="image" src="https://github.com/user-attachments/assets/3f80bf7e-d59a-4c9a-8650-0a06af4072f9" />

<img width="1942" height="1000" alt="image" src="https://github.com/user-attachments/assets/9c6b2974-8814-4c66-86ee-69870eda487f" />

<img width="1932" height="910" alt="image" src="https://github.com/user-attachments/assets/f7ffad31-6217-45c4-a50f-27925c3a4701" />
<img width="1822" height="750" alt="image" src="https://github.com/user-attachments/assets/9b555b2a-60c7-42d7-8788-3a070ebde180" />
