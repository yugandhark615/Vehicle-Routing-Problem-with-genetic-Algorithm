
# 🚚 Vehicle Route Prediction System

## 📌 Project Overview

The **Vehicle Route Prediction System** is a Python-based desktop application that helps users determine an efficient route between multiple locations. The application allows users to enter location names and the distances between them through an interactive **Tkinter GUI**. Using a **Greedy Algorithm**, the system predicts an optimized route by selecting the nearest unvisited location at each step, minimizing the overall travel distance.

This project demonstrates the application of **Route Optimization**, **Graph Theory**, and **GUI Development** using Python. It is suitable for learning basic optimization techniques used in logistics and transportation systems.

---

## 🚀 Features

- Interactive graphical user interface using Tkinter
- Enter any number of locations
- Input custom distance matrix
- Automatic validation of user inputs
- Predicts an efficient travel route
- Calculates total travel distance
- Displays the optimized route in an easy-to-read format
- Beginner-friendly implementation

---

## 🛠️ Technologies Used

- Python
- Tkinter
- NumPy
- Greedy Algorithm
- Graph Theory

---

## 📂 Project Structure

```
Vehicle-Route-Prediction/
│
├── main.py
├── requirements.txt
├── README.md
└── LICENSE
```

---

## ⚙️ How It Works

1. Launch the application.
2. Enter the number of locations.
3. Provide names for each location.
4. Enter the distance between every pair of locations.
5. The system creates a distance matrix.
6. A Greedy Algorithm selects the nearest unvisited location until all locations are visited.
7. The vehicle returns to the starting location.
8. The optimized route and total distance are displayed.

---

## 🔄 Algorithm Workflow

```
Start
   │
   ▼
Enter Number of Locations
   │
   ▼
Enter Location Names
   │
   ▼
Input Distance Matrix
   │
   ▼
Create Distance Matrix
   │
   ▼
Apply Greedy Route Algorithm
   │
   ▼
Generate Best Route
   │
   ▼
Calculate Total Distance
   │
   ▼
Display Results
```

---

## 💻 Installation

### Clone the Repository

```bash
git clone https://github.com/yourusername/Vehicle-Route-Prediction.git
```

### Navigate to the Project

```bash
cd Vehicle-Route-Prediction
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Application

```bash
python main.py
```

---

## 📦 Requirements

```
Python 3.8+
numpy
tkinter
```

Install manually:

```bash
pip install numpy
```

> **Note:** Tkinter comes pre-installed with most Python distributions.

---

## 📸 Application Workflow

- Enter the number of locations.
- Provide location names.
- Fill in the distance matrix.
- Click **Save Matrix**.
- View the optimized vehicle route and total travel distance.

---

## 🎯 Applications

- Logistics and Supply Chain Management
- Delivery Route Planning
- Transportation Systems
- Fleet Management
- Courier Services
- Educational Demonstrations of Route Optimization
- Smart Mobility Applications

---

## 📈 Future Enhancements

- Implement Dijkstra's Algorithm for shortest paths
- Add Genetic Algorithm or Ant Colony Optimization for better route optimization
- Integrate Google Maps API for real-world navigation
- Support live traffic updates
- Display routes visually on a map
- Export route reports as PDF or Excel
- Multi-vehicle route optimization
- GPS integration for real-time tracking

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a Pull Request.

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**K Yugandhar**

B.Tech – Computer Science and Engineering (Artificial Intelligence & Machine Learning)

Interested in Artificial Intelligence, Machine Learning, Python Development, Optimization Algorithms, and Software Engineering.

---

## ⭐ Support

If you found this project helpful, please consider giving it a **⭐ Star** on GitHub to support future development.