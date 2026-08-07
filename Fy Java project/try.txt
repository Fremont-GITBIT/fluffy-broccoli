
package digitalnotebook;
import digitalnotebook.highlighter.HighlighterFactory;
import digitalnotebook.shapes.ShapeFactory;
import javafx.scene.transform.Scale;
import javafx.application.Application;
import javafx.geometry.Insets;
import javafx.scene.Scene;
import javafx.scene.control.*;
import javafx.scene.input.MouseEvent;
import javafx.scene.layout.*;
import javafx.scene.paint.Color;
import javafx.scene.shape.*;
import javafx.stage.Stage;

import java.io.*;

public class Main extends Application {

    private Pane drawPane;
    private ListView<String> notebookList;
    private File baseDir = new File("notebooks");

    private boolean drawEnabled = false;
    private boolean eraseEnabled = false;
    private boolean teacherMode = false;
    private boolean highlightEnabled = false;
    private String highlightColor = "yellow";
    private double lastX, lastY;
    private Color brushColor = Color.BLACK;
    private double brushSize = 2;

    @Override
    public void start(Stage stage) {

        if (!baseDir.exists()) baseDir.mkdir();

        notebookList = new ListView<>();
        loadNotebooks();

        notebookList.setCellFactory(lv -> {
            ListCell<String> cell = new ListCell<>();
            cell.textProperty().bind(cell.itemProperty());

            ContextMenu menu = new ContextMenu();
            MenuItem rename = new MenuItem("Rename");
            MenuItem delete = new MenuItem("Delete");

            rename.setOnAction(e -> {
                String oldName = cell.getItem();
                if (oldName == null) return;

                TextInputDialog d = new TextInputDialog(oldName);
                d.setHeaderText("Rename Notebook");

                d.showAndWait().ifPresent(newName -> {
                    File oldFile = new File(baseDir, oldName + ".data");
                    File newFile = new File(baseDir, newName + ".data");

                    if (oldFile.exists()) oldFile.renameTo(newFile);
                    notebookList.getItems().set(cell.getIndex(), newName);
                });
            });

            delete.setOnAction(e -> {
                String name = cell.getItem();
                if (name == null) return;

                Alert a = new Alert(Alert.AlertType.CONFIRMATION);
                a.setHeaderText("Delete Notebook?");
                a.setContentText(name);

                a.showAndWait().ifPresent(res -> {
                    if (res == ButtonType.OK) {
                        File f = new File(baseDir, name + ".data");
                        if (f.exists()) f.delete();

                        notebookList.getItems().remove(name);
                        drawPane.getChildren().clear();
                    }
                });
            });

            menu.getItems().addAll(rename, delete);

            cell.emptyProperty().addListener((obs, wasEmpty, isEmpty) -> {
                cell.setContextMenu(isEmpty ? null : menu);
            });

            return cell;
        });

        Button addBtn = new Button("+ Add");

        VBox left = new VBox(10, new Label("Notebooks"), notebookList, addBtn);
        left.setPadding(new Insets(10));
        left.setPrefWidth(200);

        drawPane = new Pane();
        drawPane.setStyle("-fx-background-color:white;");
        drawPane.setPrefSize(1000, 600);

        Scale scale = new Scale(1, 1, 0, 0);
        drawPane.getTransforms().add(scale); // IMPORTANT for limits
        drawPane.setOnScroll(e -> {

            if (!e.isControlDown()) return;

            double zoomFactor = (e.getDeltaY() > 0) ? 1.1 : 0.9;

            double newScale = scale.getX() * zoomFactor;

            if (newScale < 0.5 || newScale > 3) return;

            scale.setX(newScale);
            scale.setY(newScale);
        });
        // DRAW
        drawPane.setOnMousePressed(e -> {
            if (drawEnabled) {
                lastX = e.getX();
                lastY = e.getY();
            }
            if (eraseEnabled) eraseAt(e.getX(), e.getY());
        });

        drawPane.setOnMouseDragged(e -> {

            double x = e.getX();
            double y = e.getY();

            // 🚫 STOP drawing outside canvas
            if (x < 0 || y < 0 || x > drawPane.getWidth() || y > drawPane.getHeight()) {
                return;
            }

            if (drawEnabled || highlightEnabled) {

                Line line;

                if (highlightEnabled) {
                    line = HighlighterFactory.create(lastX, lastY, x, y, highlightColor);
                } else {
                    line = new Line(lastX, lastY, x, y);
                    line.setStroke(brushColor);
                    line.setStrokeWidth(brushSize);
                }

                drawPane.getChildren().add(line);

                lastX = x;
                lastY = y;
            }

            if (eraseEnabled) eraseAt(x, y);
        });

        ToggleButton drawBtn = new ToggleButton("Draw");
        ToggleButton eraserBtn = new ToggleButton("Eraser");
        ToggleButton teacherBtn = new ToggleButton("Teacher");

        MenuButton insertMenu = new MenuButton("Insert");
        MenuItem textItem = new MenuItem("Text Box");
        MenuItem tableItem = new MenuItem("Table");
        insertMenu.getItems().addAll(textItem, tableItem);

        MenuButton shapeMenu = new MenuButton("Shapes");
        MenuItem rectItem = new MenuItem("Rectangle");
        MenuItem circleItem = new MenuItem("Circle");
        MenuItem lineItem = new MenuItem("Line");
        shapeMenu.getItems().addAll(rectItem, circleItem, lineItem);

        Button saveBtn = new Button("Save");

        MenuButton highlightMenu = new MenuButton("Highlighter");

        MenuItem y = new MenuItem("Yellow");
        MenuItem p = new MenuItem("Pink");
        MenuItem g = new MenuItem("Green");
        MenuItem b = new MenuItem("Blue");
        MenuItem r = new MenuItem("Red");

        highlightMenu.getItems().addAll(y, p, g, b, r);

        ToggleButton highlightBtn = new ToggleButton("Highlight");

        ColorPicker brushColorPicker = new ColorPicker(Color.BLACK);
        Slider brushSizeSlider = new Slider(1, 10, 2);

        ToolBar bar = new ToolBar(
                drawBtn, eraserBtn, highlightBtn,
                teacherBtn, insertMenu, shapeMenu,
                highlightMenu,
                new Label("Brush"), brushColorPicker,
                new Label("Size"), brushSizeSlider,
                saveBtn
        );

        VBox right = new VBox(bar, drawPane);
        VBox.setVgrow(drawPane, Priority.ALWAYS);

        HBox root = new HBox(left, right);
        HBox.setHgrow(right, Priority.ALWAYS);

        stage.setScene(new Scene(root, 1200, 700));
        stage.setTitle("Notebook");
        stage.show();

        drawBtn.setOnAction(e -> {
            drawEnabled = drawBtn.isSelected();
            eraseEnabled = false;
            eraserBtn.setSelected(false);
        });

        eraserBtn.setOnAction(e -> {
            eraseEnabled = eraserBtn.isSelected();
            drawEnabled = false;
            drawBtn.setSelected(false);
        });
        highlightBtn.setOnAction(e -> {
            highlightEnabled = highlightBtn.isSelected();
            drawEnabled = false;
            eraseEnabled = false;
            drawBtn.setSelected(false);
            eraserBtn.setSelected(false);
        });
        y.setOnAction(e -> highlightColor = "yellow");
        p.setOnAction(e -> highlightColor = "pink");
        g.setOnAction(e -> highlightColor = "green");
        b.setOnAction(e -> highlightColor = "blue");
        r.setOnAction(e -> highlightColor = "red");
        brushColorPicker.setOnAction(e -> {
            brushColor = brushColorPicker.getValue();
        });
        brushSizeSlider.valueProperty().addListener((obs, o, n) -> {
            brushSize = n.doubleValue();
        });
        // TEXT
        textItem.setOnAction(e -> {
            TextArea ta = new TextArea();
            ta.setLayoutX(100);
            ta.setLayoutY(100);
            ta.setPrefWidth(200);
            ta.setWrapText(true);
            ta.setPrefHeight(50);
            ta.setMinHeight(50);
            ta.textProperty().addListener((obs, oldVal, newVal) -> {
                int lines = newVal.split("\n", -1).length;
                ta.setPrefHeight(lines * 24 + 20);
            });
            makeDraggable(ta);
            addDeleteOption(ta);

            drawPane.getChildren().add(ta);
        });

        // TABLE
        tableItem.setOnAction(e -> {
            TextInputDialog rr = new TextInputDialog("3");
            rr.setHeaderText("Rows");

            rr.showAndWait().ifPresent(rs -> {
                TextInputDialog c = new TextInputDialog("3");
                c.setHeaderText("Columns");

                c.showAndWait().ifPresent(cs -> {

                    int rows = Integer.parseInt(rs);
                    int cols = Integer.parseInt(cs);

                    GridPane gp = new GridPane();
                    gp.setStyle("-fx-border-color:black;");

                    for (int i = 0; i < rows; i++) {
                        for (int j = 0; j < cols; j++) {
                            TextField tf = new TextField();
                            tf.setPrefSize(80, 40);
                            gp.add(tf, j, i);
                        }
                    }

                    gp.setLayoutX(100);
                    gp.setLayoutY(100);

                    makeDraggable(gp);
                    addDeleteOption(gp);

                    drawPane.getChildren().add(gp);
                });
            });
        });

        // SHAPES
        rectItem.setOnAction(e -> {
            Rectangle rr = ShapeFactory.createRectangle(100, 100);
            makeDraggable(rr);
            addDeleteOption(rr);
            drawPane.getChildren().add(rr);
        });

        circleItem.setOnAction(e -> {
            Circle c = ShapeFactory.createCircle(150, 150);
            makeDraggable(c);
            addDeleteOption(c);
            drawPane.getChildren().add(c);
        });

        lineItem.setOnAction(e -> {
            Line l = ShapeFactory.createLine(100, 100);
            makeDraggable(l);
            addDeleteOption(l);
            drawPane.getChildren().add(l);
        });

        saveBtn.setOnAction(e -> saveFile());
        notebookList.getSelectionModel().selectedItemProperty().addListener((obs, o, n) -> loadFile(n));

        addBtn.setOnAction(e -> {
            TextInputDialog d = new TextInputDialog();
            d.showAndWait().ifPresent(name -> notebookList.getItems().add(name));
        });
    }

    // SAVE
    private void saveFile() {
        String name = notebookList.getSelectionModel().getSelectedItem();
        if (name == null) return;

        try (PrintWriter out = new PrintWriter(new File(baseDir, name + ".data"))) {

            for (var node : drawPane.getChildren()) {

                if (node instanceof TextArea ta) {
                    out.println("TEXT|" + ta.getLayoutX() + "|" + ta.getLayoutY() + "|" + ta.getText());
                }

                else if (node instanceof GridPane gp) {
                    int rows = 0, cols = 0;

                    for (var child : gp.getChildren()) {
                        Integer r = GridPane.getRowIndex(child);
                        Integer c = GridPane.getColumnIndex(child);
                        rows = Math.max(rows, r == null ? 0 : r);
                        cols = Math.max(cols, c == null ? 0 : c);
                    }

                    rows++; cols++;

                    out.println("TABLE|" + gp.getLayoutX() + "|" + gp.getLayoutY() + "|" + rows + "|" + cols);

                    for (var child : gp.getChildren()) {
                        if (child instanceof TextField tf) {
                            int r = GridPane.getRowIndex(tf) == null ? 0 : GridPane.getRowIndex(tf);
                            int c = GridPane.getColumnIndex(tf) == null ? 0 : GridPane.getColumnIndex(tf);
                            out.println("CELL|" + r + "|" + c + "|" + tf.getText());
                        }
                    }

                    out.println("ENDTABLE");
                }

                else if (node instanceof Rectangle r) {
                    out.println("RECT|" + r.getLayoutX() + "|" + r.getLayoutY() + "|" + r.getWidth() + "|" + r.getHeight());
                }

                else if (node instanceof Circle c) {
                    out.println("CIRCLE|" + c.getLayoutX() + "|" + c.getLayoutY() + "|" + c.getRadius());
                }

                else if (node instanceof Line l) {

                    Color c = (Color) l.getStroke();
                    String color = c.toString();
                    double size = l.getStrokeWidth();

                    String type = (l.getOpacity() < 1.0) ? "HIGHLIGHT" : "DRAW";

                    out.println(type + "|" + l.getStartX() + "|" + l.getStartY() + "|" +
                            l.getEndX() + "|" + l.getEndY() + "|" + color + "|" + size);
                }
            }

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    // LOAD (SHAPES FIXED HERE)
    private void loadFile(String name) {
        drawPane.getChildren().clear();

        File file = new File(baseDir, name + ".data");
        if (!file.exists()) return;

        try (BufferedReader br = new BufferedReader(new FileReader(file))) {

            String line;

            while ((line = br.readLine()) != null) {

                if (line.startsWith("TEXT|")) {
                    String[] p = line.split("\\|", 4);

                    TextArea ta = new TextArea(p[3]);
                    ta.setLayoutX(Double.parseDouble(p[1]));
                    ta.setLayoutY(Double.parseDouble(p[2]));

                    // ✅ ADD HERE
                    ta.setWrapText(true);
                    ta.setPrefHeight(50);
                    ta.setMinHeight(50);

                    ta.textProperty().addListener((obs, oldVal, newVal) -> {
                        int lines = newVal.split("\n", -1).length;
                        ta.setPrefHeight(lines * 24 + 20);
                    });

                    makeDraggable(ta);
                    addDeleteOption(ta);
                    drawPane.getChildren().add(ta);
                }

                else if (line.startsWith("TABLE|")) {
                    String[] p = line.split("\\|");

                    GridPane gp = new GridPane();
                    gp.setLayoutX(Double.parseDouble(p[1]));
                    gp.setLayoutY(Double.parseDouble(p[2]));
                    gp.setStyle("-fx-border-color:black;");

                    int rows = Integer.parseInt(p[3]);
                    int cols = Integer.parseInt(p[4]);

                    TextField[][] map = new TextField[rows][cols];

                    for (int i = 0; i < rows; i++) {
                        for (int j = 0; j < cols; j++) {
                            TextField tf = new TextField();
                            tf.setPrefSize(80, 40);
                            gp.add(tf, j, i);
                            map[i][j] = tf;
                        }
                    }

                    while (!(line = br.readLine()).equals("ENDTABLE")) {
                        String[] cp = line.split("\\|", 4);
                        map[Integer.parseInt(cp[1])][Integer.parseInt(cp[2])].setText(cp[3]);
                    }

                    makeDraggable(gp);
                    addDeleteOption(gp);
                    drawPane.getChildren().add(gp);
                }

                else if (line.startsWith("RECT|")) {
                    String[] p = line.split("\\|");
                    Rectangle r = new Rectangle(Double.parseDouble(p[3]), Double.parseDouble(p[4]));
                    r.setLayoutX(Double.parseDouble(p[1]));
                    r.setLayoutY(Double.parseDouble(p[2]));
                    r.setFill(Color.LIGHTBLUE);
                    r.setStroke(Color.BLACK);

                    makeDraggable(r);
                    addDeleteOption(r);
                    drawPane.getChildren().add(r);
                }

                else if (line.startsWith("CIRCLE|")) {
                    String[] p = line.split("\\|");
                    Circle c = new Circle(Double.parseDouble(p[3]));
                    c.setLayoutX(Double.parseDouble(p[1]));
                    c.setLayoutY(Double.parseDouble(p[2]));
                    c.setFill(Color.LIGHTGREEN);
                    c.setStroke(Color.BLACK);

                    makeDraggable(c);
                    addDeleteOption(c);
                    drawPane.getChildren().add(c);
                }

                else if (line.startsWith("DRAW|") || line.startsWith("HIGHLIGHT|")) {

                    String[] p = line.split("\\|");

                    String type = p[0];
                    double x1 = Double.parseDouble(p[1]);
                    double y1 = Double.parseDouble(p[2]);
                    double x2 = Double.parseDouble(p[3]);
                    double y2 = Double.parseDouble(p[4]);
                    String color = p[5];
                    double size = Double.parseDouble(p[6]);

                    Line l;

                    if (type.equals("HIGHLIGHT")) {
                        l = HighlighterFactory.create(x1, y1, x2, y2, color);
                    } else {
                        l = new Line(x1, y1, x2, y2);
                        l.setStroke(Color.web(color));
                        l.setStrokeWidth(size);
                    }

                    drawPane.getChildren().add(l);
                }
            }

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    private void makeDraggable(javafx.scene.Node node) {
        final double[] offset = new double[2];
        node.addEventFilter(MouseEvent.MOUSE_PRESSED, e -> {
            if (!e.isAltDown()) return;

            offset[0] = e.getX();
            offset[1] = e.getY();
        });
        node.addEventFilter(MouseEvent.MOUSE_DRAGGED, e -> {

            // SHIFT → resize (TextArea only)
            if (e.isShiftDown()) {

                // TEXTBOX
                if (node instanceof TextArea ta) {
                    ta.setPrefWidth(Math.max(50, e.getX()));
                    ta.setPrefHeight(Math.max(50, e.getY()));
                }

                // RECTANGLE
                else if (node instanceof Rectangle r) {
                    r.setWidth(Math.max(20, e.getX()));
                    r.setHeight(Math.max(20, e.getY()));
                }

                // CIRCLE
                else if (node instanceof Circle c) {
                    c.setRadius(Math.max(10, e.getX() / 2));
                }

                // LINE
                else if (node instanceof Line l) {
                    l.setEndX(e.getX());
                    l.setEndY(e.getY());
                }

                return;
            }
            // ALT → move (existing)
            if (!e.isAltDown()) return;

            double newX = node.getLayoutX() + e.getX() - offset[0];
            double newY = node.getLayoutY() + e.getY() - offset[1];

            double width = node.getLayoutBounds().getWidth();
            double height = node.getLayoutBounds().getHeight();

            double maxX = drawPane.getWidth() - width;
            double maxY = drawPane.getHeight() - height;

            node.setLayoutX(Math.max(0, Math.min(newX, maxX)));
            node.setLayoutY(Math.max(0, Math.min(newY, maxY)));
        });

    }

    private void addDeleteOption(javafx.scene.Node node) {
        ContextMenu menu = new ContextMenu();
        MenuItem delete = new MenuItem("Delete");
        delete.setOnAction(e -> drawPane.getChildren().remove(node));
        node.setOnContextMenuRequested(e -> menu.show(node, e.getScreenX(), e.getScreenY()));
        menu.getItems().add(delete);
    }

    private void eraseAt(double x, double y) {

        double radius = 10;

        drawPane.getChildren().removeIf(n -> {
            if (n instanceof Line l) {

                double distStart = Math.hypot(l.getStartX() - x, l.getStartY() - y);
                double distEnd = Math.hypot(l.getEndX() - x, l.getEndY() - y);

                return distStart < radius || distEnd < radius;
            }
            return false;
        });
    }

    private void applyTeacherMode(boolean enable) {}

    private void loadNotebooks() {
        File[] files = baseDir.listFiles();
        if (files != null)
            for (File f : files)
                if (f.getName().endsWith(".data"))
                    notebookList.getItems().add(f.getName().replace(".data", ""));
    }

    public static void main(String[] args) {
        launch();
    }
}