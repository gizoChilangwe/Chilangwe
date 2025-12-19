public class ValidateInput {

    public static boolean hasNoSpecialCharacters(String input) {
        // Regex allows only letters and numbers
        return input.matches("[a-zA-Z0-9]+");
    }

    public static void main(String[] args) {
        String text1 = "Hello123";
        String text2 = "Hello@123";

        System.out.println(text1 + " -> " + hasNoSpecialCharacters(text1));
        System.out.println(text2 + " -> " + hasNoSpecialCharacters(text2));
    }
}
