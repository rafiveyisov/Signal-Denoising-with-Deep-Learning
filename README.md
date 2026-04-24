# Seismic Signal Denoising with Deep Learning (PyTorch)

This project is designed to denoise noisy seismic data from sensors using Deep Learning (Denoising Autoencoder). The goal is to filter out noise from seismic signals before the P-wave arrival (`itp`) and improve the overall signal quality.

## 🚀 Task & Objective

A **Denoising Autoencoder** architecture has been used to clean the sensor data. The main objectives are:

- Minimizing background noise in seismic signals.
- Improving the Signal-to-Noise Ratio (SNR).
- Building a pipeline suitable for real-time filtering.

## 📊 Dataset

- **Format:** `.npz` (NumPy compressed archive)
- **Dimensions:** `(100, 3, 9001)` - 100 samples, 3 channels (HHE, HHN, HHZ), 9001 time points.
- **Metadata:** `train.csv` (file names and `itp` - the P-wave arrival onset point).

## 🧠 Model Architecture

The project uses a **1D Convolutional Autoencoder**:

- **Encoder:** Extracts important features from the signal and reduces the temporal dimension.
- **Decoder:** Reconstructs the clean signal from the compressed representation.
- **Key Feature:** A `Linear` activation function is used in the final layer to preserve both negative and positive values of seismic amplitudes.

## 🛠️ Installation & Usage

Install the required libraries:

```bash
pip install torch numpy pandas matplotlib
To train the model and view the results:

Place the .npz files into the data/train folder.

Add the train.csv file to the root directory.

Run the training script in the Jupyter Notebook (.ipynb).

📈 Results
Model performance was evaluated using the SNR (Signal-to-Noise Ratio) metric.

Initial SNR: Started at negative values.

Final SNR Improvement: +3.72 dB (Successful noise removal).

Visual results from the project show that the model successfully nullifies the noise before the itp point while preserving the shape of the seismic wave.

💡 Bonus Features
SNR Improvement Metric: Individual SNR improvement is calculated for each signal.

Real-time Pipeline: The trained model includes a predict_denoising function that can directly clean any incoming raw data.

👨‍💻 Author
[Rafi Veyisov] - AI & ML Researcher

📅 Date
April 2026

Tips for Your README:
Add an image: Save the final plot from your notebook (the one showing +3.72 dB SNR improvement) as result.png and add it to your README using:
![Result](./result.png)
This serves as visual proof of your project's performance.

Explain itp: Briefly note that itp refers to the P-wave arrival time — useful for readers unfamiliar with geophysics.