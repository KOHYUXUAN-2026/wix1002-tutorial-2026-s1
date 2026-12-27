# Tutorial 10 — Answers


## Question 1 - Create an abstract class DiscountPolicy. 
### Abstract class
```
public abstract class DiscountPolicy{
    public abstract double computeDiscount(int count,double itemCost);
}

public class BulkDiscount extends DiscountPolicy{
    private int minimum;
    private double discountRate;

    public BulkDiscount(int minimum,double discountRate){
        this.minimum=minimum;
        this.discountRate=discountRate;
    }

    @Override
    public double computeDiscount(int count,double itemCost){
        if(count>minimum){
            return count*itemCost*discountRate;
        }
        return 0;
    }
}

public class OtherDiscount extends DiscountPolicy{
    @Override
    public double computeDiscount(int count,double itemCost){
        if(count>8){
            return itemCost*count*0.3;
        }else if(count>=6){
            return itemCost*count*0.2;
        }else if(count>=3){
            return itemCost*count*0.1;
        }else{
            return 0;
        }
    }
} 

public class combineDiscount extends DiscountPolicy{

    private DiscountPolicy first;
    private DiscountPolicy second;

    public combineDiscount(DiscountPolicy first,DiscountPolicy second){
        this.first = first;
        this.second = second;
    }

    @Override
    public double computeDiscount(int count,double itemCost){
        return Math.max(first.computeDiscount(count,itemCost),second.computeDiscount(count,itemCost));
    }
}
```

### Tester
```
public class DiscountTester{
    public static void main(String[] args) {
        double itemCost =10;
        DiscountPolicy bulk = new BulkDiscount(5,0.25);
        DiscountPolicy other = new OtherDiscount();
        DiscountPolicy[] policies ={bulk,other,new combineDiscount(bulk,other)};
        String[] names = {"BulkDiscount(5, 25%)", "OtherDiscount", "CombineDiscount"};

        System.out.printf("Item cost: RM %.2f%n", itemCost);
        System.out.printf("%-6s%-24s%-17s%s%n", "Count", names[0], names[1], names[2]);
        int[] counts = {1, 2, 3, 5, 6, 8, 9, 12};
        for (int count : counts) {
            System.out.printf("%-6d", count);
            for (int i = 0; i < policies.length; i++) {
                double discount = policies[i].computeDiscount(count, itemCost);
                String cell = String.format("RM %.2f", discount);
                System.out.printf(i == 0 ? "%-24s" : i == 1 ? "%-17s" : "%s", cell);
            }
            System.out.println();
        }
    }
}
```


## Question 2 - Create an interface Interest that has a single method computeInterest that return the monthly interest based on the balance in the account. 
### Interface
```
public interface Interest{
    double computeInterest();
}

public class SavingAccount implements Interest{
    public static final double ANNUAL_RATE = 0.005;
    private double balance;

    public SavingAccount(double balance){
        this.balance=balance;
    }
    public double getBalance(){
        return balance;
    }

    @Override
    public double computeInterest(){
        return balance*ANNUAL_RATE/12;
    }
}

public class FixedAccount implements Interest{
    public static final double ANNUAL_RATE = 0.03;
    private double balance;

    public FixedAccount(double balance){
        this.balance=balance;
    }
    public double getBalance(){
        return balance;
    }

    @Override
    public double computeInterest(){
        return balance*ANNUAL_RATE/12;
    }
}
```

### Tester
```
public class InterestTester{
    public static void main(String[] args) {
        Interest[] accounts = {new SavingAccount(12000),new FixedAccount(12000),
                               new SavingAccount(2500),new FixedAccount(50000)};
        double total = 0;
        for (Interest account : accounts) {
            double interest = account.computeInterest();
            total += interest;
            String type = account instanceof SavingAccount ? "SavingAccount" : "FixedAccount";
            System.out.printf("%-14s monthly interest: RM %.2f%n", type, interest);
        }
        System.out.printf("Total monthly interest: RM %.2f%n", total);
    }
}
```


## Question 3 - Create a class Person that implements the comparable interface. 
### class Person
```
public class Person implements Comparable<Person>{
    private String name;
    public Person(String name){
        this.name= name;
    }

    public String getName(){
        return name;
    }

    public void display(){
        System.out.println(name);
    }

    @Override
    public int compareTo(Person other){
        return name.compareTo(other.name);
    }
}
```

### Tester
```
import java.util.Arrays;
public class PersonTester{
    public static void main(String[] args){
        Person[] names ={new Person("Charlie"),new Person("Amy"),new Person("Ben")};

        System.out.println("Before sorting:");
        for (Person p : names){
            p.display();
        }

        Arrays.sort(names);

        System.out.println("After sorting:");
        for (Person p : names) {
            p.display();
        }
    
       System.out.println("Charlie compareTo Amy" + new Person("Charlie").compareTo(new Person("Amy")));
       System.out.println("Amy compareTo Ben: " + new Person("Amy").compareTo(new Person("Ben")));

    }
}
```