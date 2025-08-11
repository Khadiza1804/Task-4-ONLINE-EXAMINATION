import java.util.*;

public class Main {
    private String username;
    private String password;
    private boolean loggedIn = false;
    private Scanner sc = new Scanner(System.in);

    // MCQ Questions
    private String[] questions = {
            "1. Which of the following is not an OOP concept in Java?\n a) Encapsulation\n b) Inheritance\n c) Compilation\n d) Polymorphism",
            "2. Which data type is used to store text?\n a) String\n b) int\n c) char\n d) float",
            "3. Which keyword is used to create a class in Java?\n a) class\n b) MyClass\n c) new\n d) this"
    };

    private char[] correctAnswers = { 'c', 'a', 'a' };
    private char[] userAnswers = new char[3];

    public static void main(String[] args) {
        Main system = new Main();
        system.start();
    }

    public void start() {
        register();
        login();
        if (loggedIn) {
            menu();
        }
    }

    // Registration
    private void register() {
        System.out.println("=== Registration ===");
        System.out.print("Enter username: ");
        username = sc.nextLine();
        System.out.print("Enter password: ");
        password = sc.nextLine();
        System.out.println("Registration successful!\n");
    }

    // Login with 3 attempts
    private void login() {
        System.out.println("=== Login ===");
        for (int i = 0; i < 3; i++) {
            System.out.print("Username: ");
            String u = sc.nextLine();
            System.out.print("Password: ");
            String p = sc.nextLine();
            if (u.equals(username) && p.equals(password)) {
                System.out.println("Login successful!\n");
                loggedIn = true;
                return;
            } else {
                System.out.println("Invalid credentials. Try again.\n");
            }
        }
        System.out.println("Too many failed attempts. Exiting...");
        System.exit(0);
    }

    // Menu
    private void menu() {
        while (loggedIn) {
            System.out.println("=== Main Menu ===");
            System.out.println("1. Update Profile and Password");
            System.out.println("2. Take Exam");
            System.out.println("3. Logout");
            System.out.print("Choose an option: ");
            int choice = sc.nextInt();
            sc.nextLine(); // clear buffer

            switch (choice) {
                case 1:
                    updateProfile();
                    break;
                case 2:
                    takeExam();
                    break;
                case 3:
                    logout();
                    break;
                default:
                    System.out.println("Invalid choice.");
            }
        }
    }

    // Update username & password
    private void updateProfile() {
        System.out.print("Enter new username: ");
        username = sc.nextLine();
        System.out.print("Enter new password: ");
        password = sc.nextLine();
        System.out.println("Profile updated successfully!\n");
    }

    // Exam with timer
    private void takeExam() {
        System.out.println("=== Exam Started ===");
        long startTime = System.currentTimeMillis();
        long endTime = startTime + 60_000; // 1 minute timer

        for (int i = 0; i < questions.length; i++) {
            if (System.currentTimeMillis() > endTime) {
                System.out.println("\nTime is up! Auto-submitting...");
                break;
            }
            System.out.println(questions[i]);
            System.out.print("Your answer: ");
            char ans = sc.nextLine().toLowerCase().charAt(0);
            userAnswers[i] = ans;
        }
        submitExam();
    }

    // Calculate score
    private void submitExam() {
        int score = 0;
        for (int i = 0; i < correctAnswers.length; i++) {
            if (userAnswers[i] == correctAnswers[i]) {
                score++;
            }
        }
        System.out.println("\nExam submitted!");
        System.out.println("Your score: " + score + "/" + correctAnswers.length + "\n");
    }

    // Logout
    private void logout() {
        loggedIn = false;
        System.out.println("You have been logged out. Goodbye!");
    }
}
