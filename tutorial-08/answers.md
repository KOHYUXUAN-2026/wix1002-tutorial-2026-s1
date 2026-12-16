# Tutorial 08 — Answers


## Question 1 - Write statements for each of the following

### a. Define a class Student.
```
public class Student{
```

### b. Declare the instance variable that used to store contact number.
```
private String contactNumber; //String to keep leading zero and symbols + -
```

### c. Create the constructor that initializes the contact number to null.
```
public Student(){
    contactNumber = null;
}
```

### d. Create another constructor that assign the parameter value to the contact number.
```
public Student(String contactNumber){
    this.contactNumber = contactNumber;
}
```

### e. Create an accessor and mutator method for the contact number.
```
public String getContactNumber(){
    return contactNumber;
}
public void setContactNumber(String contactNumber){
    this.contactNumber = contactNumber;
}
```

### f. Create a method that used to display the contact number.
```
public void displayContactNumber(){
 System.out.println("Contact Number: "+contactNumber);
}
```

### g. Create an object of the class Student.
```
Student student1 = new Student();
```

### h. Change the contact number using the mutator method.
```
student1.setContactNumber("012-3456789");
```

### i. Create an object of the class Animal.
```
Animal animal1 = new Animal();
```

### j. Create an object of the class Animal that used to represent a cat.
```
Animal cat = new Animal("Cat"); //assume that is a constructor Animal(String type)
```

### k. Create an object of the class Number with the value 20 and 40.
```
Number number1 = new Number(20,40); //assume that is a  constructor Number(int first,int second)
```


## Question 2 - Write statements for each of the following.

### a. Define a class Digit.
```
public class Digit{
```

### b. Declare the instance variable that used to store a number.
```
private int num;
```

### c. Create a constructor that assign the parameter value to the number. 
```
public Digit(int num){
    this.num = num;
}
```

### d. Create a digitMultiplication method that returns the multiplication of the number. If the number is 1345, the method will return 60.
```
public int digitMultiplication(){
    int n = Math.abs(num);
    int product =1;
    do{
        product *=n%10;  //get the last digit
        n /=10;          //remove the last digit
    }while(n>0);  //num 0 return 0
    return product;
}
```

### e. Create a method that used to display the digit multiplication of the number.
```
public void displayDigitMultiplication(){
    System.out.println("Digit multiplication of "+num+" = "+digitMultiplication());
}
```

### f. Create a tester class that displays the digit multiplication of 4567.
```
public class DigitTester{
    public static void main(String[] args){
        Digit d = new Digit(4567);
        d.displayDigitMultiplication();
    }
}
```

## Question 3 - Create a class that used to represent the 2 dimension coordinate system. The class consists of constructors, instance variables, accessor and mutator method and an output method that display the x-coordinate and y-coordinate.
```
public class Coordinate{
    private double x;
    private double y;
    
    public Coordinate(){
        x = 0;
        y = 0;
    }

    public Coordinate(double x,double y){
        this.x =x;
        this.y =y;
    }

    public double getX(){
        return x;
    }

    public double getY(){
        return y;
    }

    public void setX(double x){
        this.x = x;
    }

    public void setY(double y){
        this.y = y;
    }

    public void display(){
        System.out.println("x-coordinate: "+x+" , y-coordinate: "+y);
    }
}
```

## Question 4 - Create a class Payment that accept different type of payment methods such as cash payment, cheque payment and credit card payment. For cash payment, the class accepts the amount in cash; for cheque payment, the class accepts the amount and the cheque number; for credit card payment, the class accepts the amount, card holder name, cardType, expiration date and validation code. Use the same method name for the payment.
```
public class Payment{
    private double total =0;

    //cash payment
    public void pay(double amount){
        total +=amount;
        System.out.printf("Cash amount of RM %.2f%n",amount);
    }

    //cheque payment
    public void pay(double amount,String chequeNum){
        total+=amount;
        System.out.printf("Cheque payment of RM %.2f, cheque no.%s%n",amount,chequeNum);
    }

    //credit card payment
    public void pay(double amount,String cardHolderName,String cardType,String expirationDate,String validationCode){
        total +=amount;
        System.out.printf("%s card payment of RM %.2f by %s, expires %s, code %s%n",cardType, amount, cardHolderName, expirationDate, validationCode);
    }

    public double getTotal(){
        return total;
    }
}
```

## Question 5 - Create a class Connection. The Connection class keeps track of the number of connections to the server. Whenever an object is created, a connection is established. The class has a disconnect method and a display method that display the number of connections to the server
```
public class Connection{
    private static int numberConnect = 0; //share by all object
    private boolean connected; //each object has their own connect state

    public Connection(){
        connected = true;
        numberConnect++;
    }

    public void disconnect(){
        if(connected){
            connected=false;
            numberConnect--;
        }
    }

    public static void display(){
        System.out.println("Connections to the server: "+numberConnect);
    }
}
```