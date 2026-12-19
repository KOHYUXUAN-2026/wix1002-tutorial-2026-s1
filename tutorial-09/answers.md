# Tutorial 09 — Answers



## Question 1 - Write statements for each of the following


### a.Write a static method compare that return true if two objects parameter(Student s, Teacher t) are belongs to the same class.Otherwise return false.
```
public static boolean compare(Student s,Teacher t){
    if(s==null||t==null){
        return false;
    }
    return s.getClass().equals(t.getClass()); //return class of each,not type of variable
}
```

### b.Write a static method isClass that return true if the object parameter (Student s) is belong to any descendent class of Person.Otherwise return false.
```
public static boolean isClass(Student s){
    return s instanceof Person && !s.getClass().equals(Person.class);
}
```

## Question 2 - Define a class Organism. The class contains the initial size of the organism and the growth rate. Create a constructor to initialize the instance variables. Then, define a class Animal. Animal is an organism that has extra instance variable which is the amount of eating need. Create a constructor to initialize the instance variable and a method to display the Animal instance variables.
```
public class Organism{
    private double size;
    private double rate;
    public Organism(double size,double rate){
        this.size =size;
        this.rate= rate;
    }

    @Override 
    public String toString(){ //override the toString Object
        return "Initial size: "+size+", Growth Rate: "+rate;
    }
}

public class Animal extends Organism{
    private double amountEat;
    public Animal(double size,double rate,double amountEat){
        super(size,rate);
        this.amountEat = amountEat;
    }
    
    public void display(){
        System.out.println(super.toString()+", Amount of eating need: "+amountEat);
    }
}
```

## Question 3 - Define a class PaySystem. The class consists of the payrate per hour and the number of hours. The class also contains a method to return the total pay for a given amount of hours and a method to display the total payment. Derive a class RegularPay from PaySystem that has a constructor and did not override any base methods. Derived a class SpecialPay from PaySystem that override the base method and return the total pay plus 30% commission.
```
public class PaySystem{
    private double payrate;
    private double hours;
    public PaySystem(double payrate,double hours){
        this.payrate=payrate;
        this.hours=hours;
    }

    public double computePay(double hours){
        return payrate*hours;
    }

    public void display(){
        System.out.printf("Total payment for %.1f hours: RM %.2f%n", hours, computePay(hours));
    }   
}

 public class RegularPay extends PaySystem{
    public RegularPay(double payrate,double hours){
        super(payrate,hours);
    }
}

public class SpecialPay extends PaySystem{
    public SpecialPay(double payrate,double hours){
        super(payrate,hours);
    }

    @Override
    public double computePay(double hours){
        return super.computePay(hours)*1.3;
    }
}
```

## Question 4 - Define a class PurchaseSystem. The class consists of product code, unit price, quantity and total price. Besides the class consists of a method to compute the total price and a display method. Derived a class SugarPurchase from PurchaseSystem. This new class add a sugar weight attributed and override the method to compute the total price as unit price*quantity*sugar weight. 
```
public class PurchaseSystem{
    private String code;
    private double price;
    private int quantity;
    private double total;
    
    public PurchaseSystem(String code,double price,int quantity){
        this.code = code;
        this.price = price;
        this.quantity = quantity;
    }

    public double computeTotal(){
      total =price*quantity;
      return total;
    }
    
    protected void setTotal(double total) {
        this.total = total;
    }

    public void display(){
        computeTotal();
        System.out.printf("Product %s: RM %.2f x %d = RM %.2f%n",code, price, quantity, total);
    }
}

public class SugarPurchase extends PurchaseSystem{
    private double sugarWeight;
    
    public SugarPurchase(String code,double price,int quantity,double sugarWeight){
        super(code,price,quantity);
        this.sugarWeight=sugarWeight;
    }
    
    @Override
    public double computeTotal(){
        double result=super.computeTotal()*sugarWeight;
        setTotal(result);
        return result; //total is private,cannot use
    }

    @Override
    public void display(){
        super.display();
        System.out.println("Sugar weight: " + sugarWeight + " kg");
    }
}
```