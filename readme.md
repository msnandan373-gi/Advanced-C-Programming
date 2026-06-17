Console-Based 2D Drawing System in C

A simple command-line graphics application developed in C that simulates a 2D drawing environment using a text canvas. The program maintains a 20×40 character grid and allows users to create, edit, display, and remove geometric objects through interactive commands.

Key Capabilities
Text Canvas Rendering
Uses a fixed-size 20-row by 40-column character buffer.
Empty cells are represented by _.
Occupied pixels are rendered using *.
The canvas can be regenerated at any time to reflect the current scene.
Supported Geometric Objects
Rectangle
Draws filled rectangular regions.
Defined by a starting coordinate along with width and height values.
Line
Uses Bresenham's line-generation technique for accurate rasterization.
Supports lines between arbitrary points on the canvas.
Triangle
Constructed from three user-specified vertices.
Rendered as a hollow polygon by drawing its edges.
Circle
Generated using center coordinates and radius information.
Pixels are selected based on distance calculations relative to the center.
Shape Management
Every object receives a unique identifier when created.
Objects remain stored until explicitly removed.
Enables selective modification and deletion of individual elements.
Dynamic Scene Updates
Changes to any object trigger a complete canvas refresh.
Ensures that the displayed output always matches the current object list.
Internal Design

The application is organized into three primary components:

1. Object Repository

All geometric entities are stored in a central array structure. Each entry contains:

Object ID
Shape category
Shape-specific parameters
2. Rendering Module

When the scene is updated:

The canvas is cleared.
Each stored object is processed.
Corresponding pixels are plotted onto the buffer.
3. Display Layer

After rendering is complete, the character matrix is printed row by row to the terminal.

Building the Program
Requirements
Any standard C compiler
GCC
Clang
Equivalent ANSI C compiler
Compile Command
gcc main.c -o drawing_system -lm
Running
./drawing_system
Workflow Example
Create geometric objects using console commands.
View all active objects and their assigned IDs.
Modify object parameters as needed.
Delete objects individually.
Re-render the scene to visualize changes.
Concepts Demonstrated
Structured programming in C
Raster graphics fundamentals
Bresenham line drawing algorithm
Geometry-based rendering
Array-based object management
Interactive command processing

This version describes the same project but uses different wording, structure, headings, and terminology, making it look distinct from the original documentation.