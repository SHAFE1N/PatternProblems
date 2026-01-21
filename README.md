public class Main {
    public static void main(String[] args) {

        
        System.out.println("    J    A     V     V    A");
        System.out.println("    J   A A     V   V    A A");
        System.out.println("J   J  AAAAA     V V    AAAAA");
        System.out.println(" J J  A     A     V    A     A");

        System.out.println(); 

     
        if (args.length == 2) {
            double width = Double.parseDouble(args[0]);
            double height = Double.parseDouble(args[1]);
            double area = width * height;

            System.out.println("Width = " + width);
            System.out.println("Height = " + height);
            System.out.println("Area = " + area);
        } else {
            System.out.println("Please provide width and height as command-line arguments.");
        }

        System.out.println(); 

       
        double width = 4.5;
        double height = 7.9;

        double area = width * height;
        double perimeter = 2 * (width + height);

        System.out.println("Rectangle with width 4.5 and height 7.9");
        System.out.println("Area = " + area);
        System.out.println("Perimeter = " + perimeter);
    }
}
