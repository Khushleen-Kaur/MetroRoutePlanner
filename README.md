# 🚇 Metrovia – Smart Metro Navigation

**Metrovia** is a Java-based console application that helps users find the shortest route between metro stations using Dijkstra's Shortest Path Algorithm.

It offers two modes of navigation: a predefined metro network and a personalized map that users can create themselves. The application calculates the minimum travel distance and provides an estimated travel time between the selected stations.

## ✨ Features

### 1. Standard Map
- Explore a predefined metro network.
- View the graphical representation of the metro network.
- Display all stations and their neighbouring stations.
- View the network in the form of an adjacency list.
- Find the shortest route between two stations.

### 2. Personalized Map
- Create your own metro network by entering the number of stations.
- Define neighbouring stations and distances between them.
- View your custom network through station listings and adjacency lists.
- Find the shortest route between any two stations in your created network.

### 3. Shortest Route Calculation
- Implements **Dijkstra's Algorithm** to find the minimum-distance path.
- Uses a **PriorityQueue (Min-Heap)** for efficient station selection.
- Tracks parent stations to reconstruct the shortest route.
- Calculates the estimated travel time based on an assumed average metro speed of 75 km/hr.

### 4. Input Validation
- Validates source and destination stations.
- Handles invalid menu inputs using exception handling.
- Provides error messages for invalid inputs.

## 🛠️ Technologies & Concepts Used

| Technology / Concept | Application |
|---|---|
| Java | Core programming language |
| HashMap | Stores the metro network |
| Nested HashMaps | Represents weighted adjacency lists |
| PriorityQueue | Implements Min-Heap for Dijkstra's algorithm |
| Dijkstra's Algorithm | Finds the shortest route |
| Graphs | Represents metro stations and connections |
| Exception Handling | Handles invalid inputs |

## 📂 Project Structure

```text
Metrovia/
│
└── src/
    │
    ├── App/
    │   ├── Main.java
    │   └── ShortestRoute.java
    │
    ├── StandardMap/
    │   ├── StandardGraph.java
    │   ├── StandardMapUI.java
    │   ├── StandardMenu.java
    │   └── Validation.java
    │
    └── PersonalizedMap/
        ├── PersonalizedGraph.java
        ├── PersonalizedMapUI.java
        ├── PersonalizedMenu.java
        └── Validation.java
```

## ⚙️ Getting Started

### Prerequisites
- Java Development Kit (JDK 8 or above)
- Any Java-supported IDE or terminal

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Khushleen-Kaur/MetroRoutePlanner.git
```

**2. Navigate to the project directory**

```bash
cd MetroRoutePlanner
```

**3. Compile the Java files**

From the project root directory, execute:

```bash
javac -d out src/App/*.java src/StandardMap/*.java src/PersonalizedMap/*.java
```

**4. Run the application**

```bash
java -cp out App.Main
```

## 🚀 How to Use

1. Run the application.
2. Choose between Standard Map and Personalized Map.
3. Explore the available stations and connections.
4. Select the shortest route option.
5. Enter your source and destination stations.
6. View the minimum distance, estimated travel time, and shortest route.

For Personalized Map:
1. Select the Personalized Map option.
2. Choose Create a Graph.
3. Enter the number of stations.
4. Provide station names, neighbouring stations, and their connecting distances.
5. Use the available options to explore your graph and calculate routes.

## 🧠 Algorithm: Dijkstra's Shortest Path

Metrovia uses Dijkstra's algorithm to determine the shortest path between two stations in a weighted graph.

**How it works:**

1. Initialize the distance of every station to infinity.
2. Set the source station's distance to zero.
3. Insert the source station into a PriorityQueue.
4. Extract the station with the minimum current distance.
5. Relax its neighbouring stations and update their distances if a shorter path is found.
6. Store parent stations to reconstruct the shortest path.
7. Continue until all reachable stations have been processed.

**Time Complexity:** 

With an adjacency-list representation and a binary min-heap PriorityQueue, the standard complexity is approximately:

`O((V + E) log V)`

Where:
- `V` = Number of vertices (stations).
- `E` = Number of edges (connections).

## 🔮 Future Enhancements

- Add support for dynamically generated graphical metro maps.
- Include estimated travel time based on actual route information.
- Improve handling of disconnected and isolated stations.
- Introduce additional metro networks and stations.
- Develop a graphical user interface for a better navigation experience.

## 👩‍💻 Developer

**Khushleen Kaur**

*Built with brainstorming, curiosity, countless errors, debugging, and lots of learning — powered by Java, Graphs, and Dijkstra's Algorithm.*