## **Congestion Prediction using CNN in VLSI Design**

**(B.Tech Project | Under the Supervision of Dr. Binod Kumar & Dr. Palash Das)**

**Overview:**

Modern VLSI designs contain millions of cells, making the routing process extremely complex.
Congestion during placement can lead to:

Routing failure

Increased wirelength

Timing degradation

Delay in design closure

This project introduces a CNN-based congestion prediction model that predicts routing hotspots before routing is performed. This significantly improves Physical Design flow efficiency.

🎯 Motivation:

Reduce expensive P&R iterations

Achieve faster timing closure

Improve layout routability

Enable ML-driven optimization in modern EDA tools

📂 Data Extraction:

We extract key physical design parameters from:

LEF – Technology rules, metal layers, pin shapes

DEF – Standard cell location, macro placement

Verilog (.v) – Connectivity information

🏗 Feature Engineering:

The design is converted into grid-based spatial maps suitable for CNNs:

Feature	Description
Macro Mask	Detects macro blockages
Pin Density	Identifies pin-congested regions
Cell Density	Standard-cell clustering indicators
RUDY Map	Routing demand estimation

Final Input Shape:

4 × 256 × 256 (4 channels: macro/pin/cell/RUDY)

Label Generation:

Congestion label maps are computed using a formula:

Y = α × RUDY + β × PinDensity + γ × CellDensity


Normalized to the range: [0, 1]

Output Shape:

256 × 256 × 1

🤖 Model Architecture – CNN

A U-Net-like Convolutional Neural Network is built with:

Downsampling + Upsampling blocks

Skip connections

MSE loss for pixel-wise learning

Output → Congestion heatmap prediction

📈 Results:

The model accurately predicts hotspot areas and follows ground truth patterns from routing.

| Design      | MSE ↓    | MAE ↓    | RMSE ↓   | PSNR ↑ | SSIM ↑ |
| ----------- | -------- | -------- | -------- | ------ | ------ |
| Superblue1  | 0.006460 | 0.050758 | 0.080374 | 21.89  | 0.7127 |
| Superblue3  | 0.001320 | 0.023436 | 0.036329 | 28.79  | 0.8358 |
| Superblue7  | 0.001268 | 0.023790 | 0.035614 | 28.96  | 0.8106 |
| Superblue16 | 0.001080 | 0.020970 | 0.032860 | 29.66  | 0.8183 |


✔ High SSIM → strong similarity between predicted vs actual
✔ Generalizes across multiple industrial superblue benchmarks

🔥 Visual Output:

Model Predicted vs True Congestion Heatmaps:
(Add your inference result images here)
Example:

images/superblue1_true_pred.png
images/superblue3_true_pred.png

🚀 Key Advantages:

Detects routing issues early

Reduces routing congestion failures

Saves development time and cost

Supports ML-driven EDA automation

🔮 Future Scope:

Hybrid CNN + GNN learning

Transformers for improved spatial understanding

Better labels using detailed routing

Data augmentation for wider applicability

🧑‍💻 Contributor:

👤 Binay Suman (B22CS019)

📝 Academic Note:

This project demonstrates the effectiveness of Machine Learning in VLSI Physical Design Automation and supports the evolution of intelligent EDA tools.
