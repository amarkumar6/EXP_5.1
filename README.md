import java.io.*;
import java.util.*;

// ---------- Class for Student (Serialization Part) ----------
class Student implements Serializable {
    private static final long serialVersionUID = 1L;
    int studentID;
    String name;
    double grade;

    public Student(int studentID, String name, double grade) {
        this.studentID = studentID;
        this.name = name;
        this.grade = grade;
    }

    public void display() {
        System.out.println("Student ID: " + studentID);
        System.out.println("Name: " + name);
        System.out.println("Grade: " + grade);
    }
}

// ---------- Class for Employee (File Handling Part) ----------
class Employee implements Serializable {
    private static final long serialVersionUID = 1L;
    int empID;
    String name;
    String designation;
    double salary;

    public Employee(int empID, String name, String designation, double salary) {
        this.empID = empID;
        this.name = name;
        this.designation = designation;
        this.salary = salary;
    }

    @Override
    public String toString() {
        return "Employee ID: " + empID + ", Name: " + name +
               ", Designation: " + designation + ", Salary: " + salary;
    }
}

// ---------- Main Class for Experiment ----------
public class Main{

    static Scanner sc = new Scanner(System.in);

    public static void main(String[] args) {
        while (true) {
            System.out.println("\n========= EXPERIMENT 2.2 =========");
            System.out.println("Develop Java Programs Using Autoboxing, Serialization, File Handling, and Data Management");
            System.out.println("-----------------------------------");
            System.out.println("1. Sum of Integers (Autoboxing & Unboxing)");
            System.out.println("2. Serialization of Student Object");
            System.out.println("3. Employee Management System (File Handling)");
            System.out.println("4. Exit");
            System.out.print("Enter your choice: ");

            int choice;
            try {
                choice = Integer.parseInt(sc.nextLine());
            } catch (Exception e) {
                System.out.println("Invalid input! Please enter a valid number.");
                continue;
            }

            switch (choice) {
                case 1:
                    partA();
                    break;
                case 2:
                    partB();
                    break;
                case 3:
                    partC();
                    break;
                case 4:
                    System.out.println("Exiting program... Thank you!");
                    return;
                default:
                    System.out.println("Invalid choice! Try again.");
            }
        }
    }

    // ---------- Part (a): Autoboxing & Unboxing ----------
    static void partA() {
        System.out.println("\n--- Part (a): Sum of Integers Using Autoboxing & Unboxing ---");
        System.out.print("Enter integers separated by space: ");
        String input = sc.nextLine();
        String[] values = input.split("\\s+");

        ArrayList<Integer> numbers = new ArrayList<>();
        for (String val : values) {
            try {
                numbers.add(Integer.parseInt(val)); // Autoboxing
            } catch (NumberFormatException e) {
                System.out.println("Invalid input skipped: " + val);
            }
        }

        int sum = 0;
        for (Integer num : numbers) {
            sum += num; // Unboxing
        }
        System.out.println("Sum of given integers: " + sum);
    }

    // ---------- Part (b): Serialization ----------
    static void partB() {
        System.out.println("\n--- Part (b): Serialization & Deserialization of Student ---");
        try {
            System.out.print("Enter Student ID: ");
            int id = Integer.parseInt(sc.nextLine());
            System.out.print("Enter Student Name: ");
            String name = sc.nextLine();
            System.out.print("Enter Student Grade: ");
            double grade = Double.parseDouble(sc.nextLine());

            Student student = new Student(id, name, grade);

            // Serialization
            ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("student.dat"));
            oos.writeObject(student);
            oos.close();
            System.out.println("Student object serialized successfully!");

            // Deserialization
            ObjectInputStream ois = new ObjectInputStream(new FileInputStream("student.dat"));
            Student s2 = (Student) ois.readObject();
            ois.close();

            System.out.println("\nDeserialized Student Object:");
            s2.display();
        } catch (Exception e) {
            System.out.println("Error during serialization: " + e.getMessage());
        }
    }

    // ---------- Part (c): File Handling with Employee Management ----------
    static void partC() {
        while (true) {
            System.out.println("\n--- Part (c): Employee Management System ---");
            System.out.println("1. Add Employee");
            System.out.println("2. Display All Employees");
            System.out.println("3. Back to Main Menu");
            System.out.print("Enter your choice: ");
            int ch;
            try {
                ch = Integer.parseInt(sc.nextLine());
            } catch (Exception e) {
                System.out.println("Invalid input!");
                continue;
            }

            switch (ch) {
                case 1:
                    addEmployee();
                    break;
                case 2:
                    displayEmployees();
                    break;
                case 3:
                    return;
                default:
                    System.out.println("Invalid choice!");
            }
        }
    }

    static void addEmployee() {
        try {
            System.out.print("Enter Employee ID: ");
            int id = Integer.parseInt(sc.nextLine());
            System.out.print("Enter Employee Name: ");
            String name = sc.nextLine();
            System.out.print("Enter Designation: ");
            String designation = sc.nextLine();
            System.out.print("Enter Salary: ");
            double salary = Double.parseDouble(sc.nextLine());

            Employee emp = new Employee(id, name, designation, salary);

            File file = new File("employees.dat");
            boolean append = file.exists();
            ObjectOutputStream oos = append
                    ? new AppendableObjectOutputStream(new FileOutputStream(file, true))
                    : new ObjectOutputStream(new FileOutputStream(file));

            oos.writeObject(emp);
            oos.close();
            System.out.println("Employee added successfully!");
        } catch (Exception e) {
            System.out.println("Error while adding employee: " + e.getMessage());
        }
    }

    static void displayEmployees() {
        try {
            ObjectInputStream ois = new ObjectInputStream(new FileInputStream("employees.dat"));
            System.out.println("\n--- Employee Records ---");
            while (true) {
                try {
                    Employee emp = (Employee) ois.readObject();
                    System.out.println(emp);
                } catch (EOFException e) {
                    break;
                }
            }
            ois.close();
        } catch (FileNotFoundException e) {
            System.out.println("No employee records found!");
        } catch (Exception e) {
            System.out.println("Error while reading employees: " + e.getMessage());
        }
    }
}

// ---------- Helper class to prevent stream header repetition ----------
class AppendableObjectOutputStream extends ObjectOutputStream {
    public AppendableObjectOutputStream(OutputStream out) throws IOException {
        super(out);
    }
    @Override
    protected void writeStreamHeader() throws IOException {
        reset();
    }
}
