package digitalnotebook.highlighter;

import javafx.scene.paint.Color;
import javafx.scene.shape.Line;

public class HighlighterFactory {

    public static Line create(double startX, double startY, double endX, double endY, String colorName) {

        Line line = new Line(startX, startY, endX, endY);

        line.setStrokeWidth(10); // thick like highlighter
        line.setOpacity(0.1);    // transparent effect

        switch (colorName.toLowerCase()) {
            case "yellow":
                line.setStroke(Color.YELLOW);
                break;
            case "pink":
                line.setStroke(Color.HOTPINK);
                break;
            case "green":
                line.setStroke(Color.LIMEGREEN);
                break;
            case "blue":
                line.setStroke(Color.DODGERBLUE);
                break;
            case "red":
                line.setStroke(Color.RED);
                break;
            default:
                line.setStroke(Color.YELLOW);
        }

        return line;
    }
}