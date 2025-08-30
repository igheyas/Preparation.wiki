## Interview question: Knowledge of technologies and their respective strengths and weaknesses for the development of data handling and data-backed applications

# Final Version

Spoken Version

“Our forecasting approach is a wavelet-enhanced CNN ensemble. We actually use a pair of ensembles: one learns to predict the conditional mean, and the other learns to predict the conditional residuals. At the first level, we take the original demand series, decompose it with wavelets, and reconstruct separate series at each resolution level. This gives us a multivariate time series, which we normalize and then cut into 2D tensors that look like small images. These tensors are the inputs for the CNNs in both ensembles. At the following levels, we repeat the same process, but now the inputs are created from the predicted residuals of the second ensemble at the previous level. The conditional means from all levels are summed to give the final mean forecast, and the residuals predicted by the last CNN in the second ensemble are squared to give the conditional variance of the forecast. In this way, the mean path progressively refines the demand forecast, while the residual path refines the error structure, giving us both accurate predictions and reliable uncertainty estimates.”

# Other versions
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
