package digitalnotebook.shapes;

import javafx.scene.paint.Color;
import javafx.scene.shape.*;

public class ShapeFactory {

    public static Rectangle createRectangle(double x, double y) {
        Rectangle r = new Rectangle(100, 60);
        r.setLayoutX(x);
        r.setLayoutY(y);
        r.setFill(Color.LIGHTBLUE);
        r.setStroke(Color.BLACK);
        return r;
    }

    public static Circle createCircle(double x, double y) {
        Circle c = new Circle(40);
        c.setLayoutX(x);
        c.setLayoutY(y);
        c.setFill(Color.LIGHTGREEN);
        c.setStroke(Color.BLACK);
        return c;
    }

    public static Line createLine(double x, double y) {
        Line l = new Line(0, 0, 100, 0);
        l.setLayoutX(x);
        l.setLayoutY(y);
        l.setStrokeWidth(3);
        l.setStroke(Color.BLACK);
        return l;
    }
}