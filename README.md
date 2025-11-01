# Course-enrollment-Management-System
A Course Enrollment Management System is designed to simplify and automate the process of registering students for courses. It manages student information, course details, seat availability, and enrollment records in a structured way. The system ensures efficient handling of course selection, prevents conflicts like over-enrollment.
//Menu driven program to demonstrate Course Enrollment Management System.
import java.util.Scanner;
class Course {
public static String courseId1 = "CS101";
public static String courseName1 = "Java Fundamentals";
//static variables
public static String courseId2 = "CS102";
public static String courseName2 = "Advanced Data Structures";
private int availableSeats;//instance variables
public Course(int seats) {
this.availableSeats = seats; //constructor to initialise number of seats
}
public boolean enrollStudent() {
if (availableSeats > 0) {
availableSeats--; //method to check availability of seats
return true;
}
return false;
}
public int getAvailableSeats() {
return availableSeats; //method to acess the private variable availableseats
}
public void displayCourseInfo(String courseId, String courseName) {
System.out.println(courseId + " - " + courseName + "\nSeats left: " + availableSeats);
}//method to display the course information
}
class Student {
private String name;
private String email;//instance variables
private String enrolledCourseName;
public static Student student1;
public static Student student2; //static variables
public static Student student3;
public static Student student4;
public Student(String name, String email) {
this.name = name; //constructor
this.email = email;
}
public void enroll(Course course, String courseName) {
if (course.enrollStudent()) {
enrolledCourseName = courseName; //method to enroll in a course
System.out.println(name + " enrolled in " + courseName);
} else {
System.out.println("Enrollment failed. No seats available in " + courseName);
}
}
public boolean matches(String searchName) {
return name.equals(searchName); //method to check the given name is equals to
student
} //name
public void displayEnrollmentStatus() {
System.out.println("Student: " + name + "\nEmail: " + email);
if (enrolledCourseName != null) {
System.out.println("Enrolled in: " + enrolledCourseName); //method to display student
} else { //information if student is enrolled in a course
System.out.println("Not enrolled in any course.");
}
}
public static boolean addStudent(Student s) {
if (student1 == null) {
student1 = s;
return true;
} else if (student2 == null) { //method to add a student in enrollment system
student2 = s;
return true;
} else if (student3 == null) {
student3 = s;
return true;
} else if (student4 == null) {
student4 = s;
return true;
}
return false;
}
public static Student findStudent(String name) {
if (student1 != null && student1.matches(name))
return student1;
if (student2 != null && student2.matches(name)) //method to search for a
student
return student2;
if (student3 != null && student3.matches(name))
return student3;
if (student4 != null && student4.matches(name))
return student4;
return null;
}
public static void displayAllStudents() {
if (student1 != null) {
student1.displayEnrollmentStatus();
System.out.println("-----------------------------");
}
if (student2 != null) {
student2.displayEnrollmentStatus();
System.out.println("-----------------------------"); //method to display All student
} //information
if (student3 != null) {
student3.displayEnrollmentStatus();
System.out.println("-----------------------------");
}
if (student4 != null) {
student4.displayEnrollmentStatus();
System.out.println("-----------------------------");
}
}
}
public class CourseEnrollmentSystem {
public static void main(String[] args) {
Scanner scanner = new Scanner(System.in);
int count=0;
Course courseA = new Course(2); // Seats for Java Fundamentals
Course courseB = new Course(2); // Seats for Advanced Data Structures
while (true) {
System.out.println("\n--- Course Enrollment System ---");
System.out.println("1. Enroll Student");
System.out.println("2. Check Student Enrollment Status");
System.out.println("3. Display All Students Information");
System.out.println("4. Display Courses Information");
System.out.println("5. Exit");
System.out.print("Enter your choice: ");
int choice = scanner.nextInt();
scanner.nextLine(); // consume newline
switch (choice) {
case 1:count++;
if(count>4)
{
System.out.print("Seats are filled.\nAvailable Seats=0");
break;
}
System.out.print("Enter student name: ");
String name = scanner.nextLine().toUpperCase();
System.out.print("Enter email: ");
String email = scanner.nextLine();
Student newStudent = new Student(name, email); //declaring and initialising an
object
//for student class
System.out.println("Choose a course:");
System.out.println("1. " + Course.courseName1);
System.out.println("2. " + Course.courseName2);
System.out.print("Enter course choice: ");
int courseChoice = scanner.nextInt();
scanner.nextLine();
if (courseChoice == 1) {
newStudent.enroll(courseA, Course.courseName1);
} else if (courseChoice == 2) {
newStudent.enroll(courseB, Course.courseName2);
} else {
System.out.println("Invalid course choice.");
}
if (!Student.addStudent(newStudent)) {
System.out.println("Maximum student limit reached.");
}
break;
case 2:
System.out.print("Enter student name to check status: ");
String searchName = scanner.nextLine().toUpperCase();
Student found = Student.findStudent(searchName); //accessing static method
if (found != null) {
found.displayEnrollmentStatus(); //accessing static method
} else {
System.out.println("Student not found.");
}
break;
case 3:
System.out.println("\n--- All Student Information ---");
Student.displayAllStudents();
break;
case 4:
System.out.println("--- Course Info ---");
courseA.displayCourseInfo(Course.courseId1, Course.courseName1); //static
method
courseB.displayCourseInfo(Course.courseId2, Course.courseName2);
break;
case 5:
System.out.println("Exiting the System.");
System.exit(0);
return;
default:
System.out.println("Invalid choice. Try again.");
}
}
}
}
