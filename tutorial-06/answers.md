# Tutorial 06 — Answers



## Question 1 - Write statements for each of the following


### a.Define a static method that returns the maximum number from 3 integer parameters
```java
static int maxNum(int a,int b,int c){
    max = a;
    if(b>max){
        max = b;
    }
    if(c>max){
        max = c;
    }
    return max;
}
```

### b.Define a static method that that determine whether the given integer is a square number.
```java
static boolean squareNum(int num){
    if(num<0){
        return false; //no negative number
    }
    long root = Math.round(Math.sqrt(num)); //Math.sqrt may return double,so Math.round take the nearest whole number
    return root*root == num; //root is long,so that root*root cannot overflow
}
```

### c. Define a static method that use to compute combination function C(n,k).C(n,k) gives the number of different k-element subsets that can be found in a given set of n elements. C(n,k) = n! / (k! (n-k)! 
```java
static long combinational(int n,int k){ //Precondition: 0 <= k <= n <= 20 (20! is the largest factorial that fits in a long).
    return factorial(n)/(factorial(k)*factorial(n-k));
}
static long factorial(int num){
    int factor =1; //0! return 1
    for(int i=2;i<=num;i++){
        factor *=i;
    }
    return factor;
}
```

### d. Define a static method that used to determine whether the parameter is a pentagonal number. A pentagonal number is a figurate number that extends the concept of triangular and square numbers to the pentagon. Pn = ½ n(3n -1)
```java
static boolean isPentagonal(int num){
    if(num<1){ //p1=1
        return false;
    }
    long p =0;
    for(long n=1; p<num; i++){
        p = n(3*n-1)/2;
    }
    return p==num;
}
```

### e. Define a static method that displays the number of letters and the number of digits of a String parameter.
```java
static void count(String text){
    int countDigit =0;
    int countLetter =0;
    for(int i=0; i<text.length() ;i++){
        char ch = text.charAt(i);
        if(Character.isDigit(ch)){
            countDigit++;
        }
        else if(Character.isLetter(ch)){
            countLetter++;
        }
    }
    System.out.println("Number of letters: "+countLetter);
    System.out.println("Number of digits : "+countDigit);
}
```

### f. Define a static void method that generates 10 random numbers within 0 to 100 to the method’s parameter. The random numbers can be accessed by the main method. 
```java
static void ranNum(int[] num){
    for(int i=0;i<num.length;i++){
        num[i]=RANDOM.nextInt(101);
    }
}
// in main
int[] numbers = new int[10];
ranNum(numbers); // numbers now holds 10 random values
System.out.println(numbers[0]);
```

### g. Define a static void method that returns the area and the circumference of a circle given the argument is radius.Area=πr2.Circumference=2 πr
```java
static void circle(double[] result, double radius){
    result[0] = Math.PI*radius*radius; //area
    result[1] = 2*Math.PI*radius; //circumference
}
// in main
double[] circleResult = new double[2];
circle(circleResult, 2.5);
System.out.printf("area %.2f, circumference %.2f%n",
        circleResult[0], circleResult[1]);  
```

### h. Define a static method that generate random number within 0 – 10. The method will return the first random number that generate twice.
```java
static int randomTwice(){
    int[] num=new int[12];
    for(int i=0;i<12;i++){
        num[i]=RANDOM.nextInt(11);
        for(int j=0; j<i;j++){
            if(num[i]==num[j]){
                return num[i];
            }
        }
    }
    return -1;
}
```

## Question 2 - Write a program that consists of a method that can display three numbers in decreasing order.
```java
import java.util.Scanner;
public class DecreseOrder{
    // a, b and c are copies, so swapping them does not change the caller's variables.So print directly.
    static void Arrange(int a,int b,int c){
        int hold;
        if(a<b){ //now a>=b
            hold=a;
            a=b;
            b=hold;
        }
        if(a<c){
            hold=a;
            a=c;
            c=hold;
        } //now a is largest
        if(b<c){
            hold=b;
            b=c;
            c=hold;
        } //now b>=c
        System.out.println(a+" "+b+" "+c);
    }
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        System.out.print("Enter three integers: ");
        int y = sc.nextInt();
        int y = sc.nextInt();
        int z = sc.nextInt();
        System.out.print("Decreasing order : ");
        Arrange(x,y,z);
    }
}
```




