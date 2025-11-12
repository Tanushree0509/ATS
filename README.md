# Sorting Algorithm Visualizer

A beautiful, interactive web application that visualizes various sorting algorithms with stunning animations.

## Features

- **8 Sorting Algorithms**: Bubble Sort, Selection Sort, Insertion Sort, Merge Sort, Quick Sort, Counting Sort, Radix Sort, and Bucket Sort
- **Interactive Controls**: 
  - Generate random arrays
  - Adjust array size (5-100 elements)
  - Control visualization speed (0.5x to 4x)
- **Real-time Statistics**: Shows algorithm complexity and comparison count
- **Beautiful UI**: Modern glassmorphism design with smooth animations

## How to Run

### Option 1: Direct Browser (Simplest)
1. Simply double-click `index.html` to open it in your default web browser
2. The application will load and you can start using it immediately

### Option 2: Local Server (Recommended)
For better performance and to avoid CORS issues:

**Using Python:**
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```
Then open `http://localhost:8000` in your browser

**Using Node.js (if you have it installed):**
```bash
npx http-server
```
Then open the URL shown in the terminal (usually `http://localhost:8080`)

**Using VS Code:**
- Install the "Live Server" extension
- Right-click on `index.html` and select "Open with Live Server"

## How to Use

1. **Generate Array**: Click "Generate array" to create a random array
2. **Select Array Size**: Choose the size from the dropdown (5-100 elements)
3. **Choose Algorithm**: Select a sorting algorithm from the dropdown
4. **Set Speed**: Adjust the visualization speed (0.5x to 4x)
5. **Start Sorting**: Click the "Sort" button to visualize the algorithm
6. **View Stats**: After sorting, view the algorithm complexity and comparison count

## Project Structure

```
daa project/
├── index.html          # Main HTML file
├── app.js             # Application logic and event handlers
├── helper.js          # Helper class for visualization utilities
├── sort-algorithms.js # All sorting algorithm implementations
├── style.css          # Styling and animations
└── README.md          # This file
```

## Technologies Used

- HTML5
- CSS3 (with animations and glassmorphism effects)
- Vanilla JavaScript (ES6+)
- Font Awesome icons
- Google Fonts (Roboto, Poppins)

## Notes

- The visualization works best with array sizes between 10-50 for optimal viewing
- Larger arrays may take longer to visualize
- The comparison counter tracks the number of comparisons made during sorting
- All algorithms are implemented with async/await for smooth animations

## Browser Compatibility

Works on all modern browsers:
- Chrome/Edge (recommended)
- Firefox
- Safari
- Opera

Enjoy visualizing sorting algorithms! 🎉

