# **gnss-lstm-forecasting**  
## **Synthetic satellite orbit dataset generation and LSTM‑based trajectory forecasting using Python and Skyfield**

---

## **Overview**
This project explores how machine learning — specifically an **LSTM neural network** — can be applied to **satellite orbit forecasting** using synthetic GNSS‑like ephemerides.  
It combines orbital mechanics, time‑series modeling, and 3D visualization to produce both static and animated comparisons between **real** and **predicted** orbital trajectories.

The project is inspired by the concepts discussed in my LinkedIn article:  
👉 *Intelligenza Artificiale e Sistemi di Navigazione Satellitare*  
[https://www.linkedin.com/pulse/intelligenza-artificiale-e-sistemi-di-navigazione-marco-giancola-arjjf](https://www.linkedin.com/pulse/intelligenza-artificiale-e-sistemi-di-navigazione-marco-giancola-arjjf)

---

## **Global Navigation Satellite Systems (GNSS)**
Global Navigation Satellite Systems (GNSS) are satellite constellations that provide **global positioning, navigation, and timing (PNT)** services.  
They allow receivers on Earth to determine their position with high accuracy by measuring signals transmitted by orbiting satellites.

Major GNSS examples include:
- **GPS** (United States)  
- **Galileo** (European Union)  
- **GLONASS** (Russia)  
- **BeiDou** (China)

GNSS satellites broadcast precise timing and orbital information (ephemerides), enabling receivers to compute their location through trilateration.  
This project focuses on the **orbital dynamics** behind those satellites and how ML can forecast their future states.

Guided Links:  
- GNSS basics  
- Ephemerides

---

## **Project Objective**
The goal of this project is to:

- generate a **synthetic satellite orbit dataset** using Skyfield  
- train an **LSTM model** to forecast future orbital state vectors  
- compare **real vs predicted** trajectories in 3D  
- produce a **rotating‑camera animation** of the orbit prediction  
- export the animation as an **MP4 video** for documentation and portfolio use

Guided Links:  
- LSTM forecasting  
- Orbit visualization

---

## **Project Structure**
```
gnss-lstm-forecasting/
│
├── data/
│   └── satellite_state_vectors.csv        # Synthetic ephemerides dataset
│
├── models/
│   ├── lstm_orbit_predictor.h5           # Trained LSTM model
│   └── scaler.pkl                         # Fitted StandardScaler
│
├── notebooks/
│   ├── 01_generate_orbit_dataset.ipynb    # Dataset generation with Skyfield
│   └── 02_orbit_forecasting_LSTM.ipynb    # Model training and evaluation
│
├── simulation/
│   └── simulate_orbit.ipynb               # 3D visualization + MP4 animation
│
├── media/
│   └── orbit_animation.mp4                # Rotating‑camera orbit animation
│
└── README.md
```

---

## **Dataset Generation**
The dataset is created using **Skyfield**, a Python library for high‑precision astronomy.  
The workflow includes:

- selecting a satellite and time interval  
- computing position and velocity vectors in an Earth‑centered inertial frame  
- storing the state vectors (X, Y, Z, Vx, Vy, Vz) in a CSV file  
- preparing the data for time‑series forecasting

The resulting dataset mimics GNSS ephemerides and provides a clean, deterministic orbital trajectory suitable for ML experiments.

---

## **Why an LSTM?**
An **LSTM (Long Short‑Term Memory)** network is a recurrent neural architecture designed to model **temporal dependencies**.  
Satellite motion is highly deterministic and smooth, making it ideal for sequence‑based forecasting.

Reasons for choosing an LSTM:
- captures long‑range temporal patterns  
- handles sequential orbital data effectively  
- predicts future state vectors based on historical motion  
- lightweight and efficient for short‑term orbit prediction

The model is trained on sliding windows of 60 timesteps and predicts the next 6‑dimensional state vector.

---

## **Results**
The notebook `simulate_orbit.ipynb` generates:

### **1. 3D Orbit Comparison**
A static 3D plot showing:
- **Real orbit** (cyan)  
- **Predicted orbit** (orange, dashed)

This visualization highlights how closely the LSTM follows the true orbital path.

### **2. Rotating‑Camera Animation**
A dynamic 3D animation where:
- both orbits are drawn progressively  
- the camera rotates around the satellite trajectory  
- the result is exported as an **MP4 video**

This animation provides an intuitive and visually compelling way to evaluate the model’s performance.

---

## **Orbit Animation (MP4)**
The final animation is available in the `media/` folder:

🎥 **`media/orbit_animation.mp4`**

It can be used in:
- documentation  
- presentations  
- LinkedIn posts  
- portfolio demonstrations  

---

## **Technologies Used**
- Python  
- Skyfield  
- NumPy / Pandas  
- TensorFlow / Keras  
- Matplotlib (3D + animation)  
- Scikit‑learn (StandardScaler)

---

## **Future Improvements**
Potential extensions include:
- multi‑satellite forecasting  
- physics‑informed neural networks  
- Neural ODEs for orbital dynamics  
- training on real GNSS ephemerides  
- long‑term orbit prediction

---

## **Author**
**Marco Giancola**  
Technical‑scientific educator and technical writer transitioning into Data Science and AI/ML for aerospace applications.
