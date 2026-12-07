
# Sorting Algorithm Visualizer

A Java-based desktop application that visualizes popular sorting algorithms through interactive graphical animations. Built using Object-Oriented Programming (OOP) concepts and Java Swing to demonstrate how different sorting techniques work step by step.

## Features

- **Four Sorting Algorithms:** Bubble Sort, Selection Sort, Merge Sort, and Quick Sort.
- **Real-Time Visualization:** Watch elements move into sorted order.
- **Adjustable Array Size:** Generate arrays with different numbers of elements.
- **Speed Control:** Adjust the animation speed.
- **Sorting Controls:** Start, pause/resume, and reset the visualization.
- **Performance Metrics:** Track comparisons and swaps or writes.
- **Complexity Information:** View the time complexity of each algorithm.
- **Interactive GUI:** Built using Java Swing and AWT.

## Technologies Used

- Java
- Java Swing
- Java AWT
- Object-Oriented Programming (OOP)

## Sorting Algorithms and Time Complexity

| Algorithm | Best Case | Average Case | Worst Case |
|---|---|---|---|
| Bubble Sort | O(n) | O(n²) | O(n²) |
| Selection Sort | O(n²) | O(n²) | O(n²) |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) |

*Note: Bubble Sort achieves O(n) best-case time when the implementation detects an already sorted array.*

## OOP Concepts Applied

- **Encapsulation:** Organizing data and methods within classes.
- **Abstraction:** Separating sorting logic from visualization.
- **Inheritance:** Reusing functionality through class relationships, where applicable.
- **Polymorphism:** Supporting different sorting implementations through common interfaces or methods, where applicable.

## Project Structure

```text
SortingVisualizer/
│
├── SortingVisualizer.java
├── README.md
└── Other project files
```

## Prerequisites

- Java Development Kit (JDK) 17 or later
- Visual Studio Code or another Java-compatible IDE

Verify your Java installation:

```bash
java -version
javac -version
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/ritulsrivastava007/college-projects.git
```

2. Navigate to the project directory:

```bash
cd college-projects/OOP/SortingVisualizer
```

3. Compile the Java program:

```bash
javac SortingVisualizer.java
```

4. Run the application:

```bash
java SortingVisualizer
```

## Learning Outcomes

- Understanding sorting algorithms and their time complexities.
- Implementing algorithms using Java.
- Applying Object-Oriented Programming principles.
- Developing graphical user interfaces with Java Swing.
- Comparing algorithm performance through operation counts.

## Future Enhancements

- Add Insertion Sort and Heap Sort.
- Compare multiple algorithms side by side.
- Display elapsed execution time.
- Add step-by-step visualization.
- Improve the interface with additional themes.

## Author

**Ritul Srivastava**

GitHub: [@ritulsrivastava007](https://github.com/ritulsrivastava007)

---

*Built as a Java and Object-Oriented Programming learning project.*
