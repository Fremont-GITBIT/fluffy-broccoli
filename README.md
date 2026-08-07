A feature-rich JavaFX Desktop Application designed for creating, editing, and managing interactive digital notebooks. The application features a freeform canvas supporting interactive freehand drawing, semi-transparentDigital Notebook Application
A feature-rich JavaFX Desktop Application designed for creating, editing, and managing interactive digital notebooks. The application features a freeform canvas supporting interactive freehand drawing, semi-transparent highlighting, shape insertion, dynamically auto-resizing text boxes, grid-based table structures, drag-and-drop manipulation, and file-based persistence.
Key Features
Notebook Management: Create, load, rename, and delete distinct notebook files saved in custom local storage (.data format).
Freehand Drawing & Highlighting:

Freehand drawing brush with configurable colors and stroke thickness.
Multi-color translucent highlighters (Yellow, Pink, Green, Blue, Red) powered by a custom factory pattern.
Eraser tool targeting drawn path endpoints.
Interactive Elements:Text Boxes: Auto-expanding text areas that grow dynamically with text height.  Grid Tables: Configurable row and column input fields for structured data entry.  Vector Shapes: Quick insertion of Rectangles, Circles, and Lines using factory modularity.  
The codebase utilizes clean separation, leveraging Design Patterns (e.g., Factory Pattern) to instantiate shapes and specialized brush stroke properties
