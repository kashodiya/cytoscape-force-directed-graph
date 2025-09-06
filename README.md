# Cytoscape.js Force-Directed Graph

A sample interactive force-directed graph built with Cytoscape.js that demonstrates network visualization capabilities.

## Features

- **Force-Directed Layout**: Uses the COSE (Compound Spring Embedder) algorithm for natural node positioning
- **Interactive Controls**: 
  - Add random nodes dynamically
  - Toggle between different layout algorithms (COSE, Circle, Grid, Random, Concentric)
  - Reset graph to original state
- **User Interactions**:
  - Drag nodes to reposition them
  - Click nodes to highlight connected edges
  - Zoom in/out with mouse wheel
  - Pan by dragging empty space
- **Responsive Design**: Clean, modern interface with visual feedback

## Demo

The graph includes 8 initial nodes (A-H) with interconnected edges that demonstrate various network relationships. You can:

1. **Add Random Nodes**: Click "Add Random Node" to dynamically add new nodes with random connections
2. **Change Layouts**: Click "Toggle Layout" to cycle through different visualization algorithms
3. **Reset**: Click "Reset Graph" to return to the original configuration
4. **Interact**: Click on any node to highlight its connections

## Technologies Used

- **Cytoscape.js**: A powerful graph theory library for visualization and analysis
- **HTML5/CSS3**: Modern web standards for structure and styling
- **JavaScript**: Interactive functionality and graph manipulation
- **Python**: Simple HTTP server for local development

## Getting Started

### Option 1: Direct File Access
Simply open `index.html` in your web browser.

### Option 2: Local Server
1. Run the Python server:
   ```bash
   python3 server.py
   ```
2. Open your browser and navigate to `http://localhost:53714`

## Graph Configuration

The force-directed layout uses the following parameters:
- **Node Repulsion**: 400,000 (prevents nodes from overlapping)
- **Edge Elasticity**: 100 (controls edge spring behavior)
- **Ideal Edge Length**: 100px
- **Gravity**: 80 (pulls nodes toward center)
- **Cooling Factor**: 0.95 (controls simulation convergence)

## Customization

You can easily customize the graph by modifying:
- **Node styles**: Colors, sizes, labels in the `style` array
- **Edge styles**: Colors, widths, arrow shapes
- **Layout parameters**: Force simulation settings
- **Initial data**: Add/remove nodes and edges in the `elements` array

## Browser Compatibility

Works in all modern browsers that support:
- HTML5 Canvas
- ES6 JavaScript features
- CSS3 transforms and animations

## License

This project is open source and available under the MIT License.
