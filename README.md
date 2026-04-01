# Days-Emotions-

     import java.util.Scanner;
      public class Main{
       public static void main(String[]args){
        Scanner scanner = new Scanner(System.in);

        String day ;

        System.out.print("Enter The Day Of The Week :");
        day = scanner.nextLine().trim().toLowerCase();

        switch(day){
            case "monday" , "tuesday" , "wednesday" , "thursday" , "friday" -> System.out.println("It Is A Weekday 😒");
            case "saturday" , "sunday" -> System.out.println("It Is A Weekend 🥳");
            default -> System.out.println(day + " is NOT a Day .");
        }




        scanner.close();
    }
}
