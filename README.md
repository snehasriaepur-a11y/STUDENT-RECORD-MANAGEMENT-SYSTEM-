# STUDENT-RECORD-MANAGEMENT-SYSTEM-
Student Record Management System using Java Collection Frame Work.
import java.util.ArrayList;
import java.util.Collections;
import java.util.Scanner;

class Student {
    int id;
    String name;
    double marks;

    Student(int id, String name, double marks) {
        this.id = id;
        this.name = name;
        this.marks = marks;
    }

    void display() {
        System.out.println(id + "\t" + name + "\t" + marks);
    }
}

public class StudentRecordManagement {

    static ArrayList<Student> students = new ArrayList<Student>();
    static Scanner sc = new Scanner(System.in);

    public static void main(String[] args) {

        int choice;

        do {
            System.out.println("\n===== STUDENT RECORD MANAGEMENT SYSTEM =====");
            System.out.println("1. Add Student");
            System.out.println("2. Display All Students");
            System.out.println("3. Search Student");
            System.out.println("4. Update Student");
            System.out.println("5. Delete Student");
            System.out.println("6. Sort Students by Marks");
            System.out.println("7. Exit");

            System.out.print("Enter your choice: ");
            choice = Integer.parseInt(sc.nextLine());

            switch (choice) {

                case 1:
                    System.out.print("Enter Student ID: ");
                    int id = Integer.parseInt(sc.nextLine());

                    boolean exists = false;

                    for (Student s : students) {
                        if (s.id == id) {
                            exists = true;
                            break;
                        }
                    }

                    if (exists) {
                        System.out.println("Student ID already exists!");
                    } else {
                        System.out.print("Enter Student Name: ");
                        String name = sc.nextLine();

                        System.out.print("Enter Student Marks: ");
                        double marks = Double.parseDouble(sc.nextLine());

                        students.add(new Student(id, name, marks));

                        System.out.println("Student added successfully!");
                    }
                    break;

                case 2:
                    if (students.isEmpty()) {
                        System.out.println("No student records found!");
                    } else {
                        System.out.println("ID\tName\tMarks");

                        for (Student s : students) {
                            s.display();
                        }
                    }
                    break;

                case 3:
                    System.out.print("Enter Student ID to search: ");
                    int searchId = Integer.parseInt(sc.nextLine());

                    boolean found = false;

                    for (Student s : students) {
                        if (s.id == searchId) {
                            System.out.println("Student Found!");
                            System.out.println("ID\tName\tMarks");
                            s.display();
                            found = true;
                            break;
                        }
                    }

                    if (!found) {
                        System.out.println("Student not found!");
                    }
                    break;

                case 4:
                    System.out.print("Enter Student ID to update: ");
                    int updateId = Integer.parseInt(sc.nextLine());

                    boolean updated = false;

                    for (Student s : students) {
                        if (s.id == updateId) {
                            System.out.print("Enter New Name: ");
                            s.name = sc.nextLine();

                            System.out.print("Enter New Marks: ");
                            s.marks = Double.parseDouble(sc.nextLine());

                            System.out.println("Student updated successfully!");
                            updated = true;
                            break;
                        }
                    }

                    if (!updated) {
                        System.out.println("Student not found!");
                    }
                    break;

                case 5:
                    System.out.print("Enter Student ID to delete: ");
                    int deleteId = Integer.parseInt(sc.nextLine());

                    boolean deleted = false;

                    for (int i = 0; i < students.size(); i++) {
                        if (students.get(i).id == deleteId) {
                            students.remove(i);
                            System.out.println("Student deleted successfully!");
                            deleted = true;
                            break;
                        }
                    }

                    if (!deleted) {
                        System.out.println("Student not found!");
                    }
                    break;

                case 6:
                    for (int i = 0; i < students.size(); i++) {
                        for (int j = i + 1; j < students.size(); j++) {

                            if (students.get(i).marks > students.get(j).marks) {
                                Collections.swap(students, i, j);
                            }
                        }
                    }

                    System.out.println("Students sorted by marks!");
                    System.out.println("ID\tName\tMarks");

                    for (Student s : students) {
                        s.display();
                    }
                    break;

                case 7:
                    System.out.println("Thank you for using Student Record Management System!");
                    break;

                default:
                    System.out.println("Invalid choice!");
            }

        } while (choice != 7);

        sc.close();
    }
}
