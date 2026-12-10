# Tutorial 07 — Answers



## Question 1 - Write statements for each of the following


### a.Store ten random integers within 0 to 1000 to a text file name integer.txt.
```
Random rand = new Random();
try{
    PrintWriter outputStream = new PrintWriter(new FileOutputStream("integer.txt"));
    for(int i=0;i<10;i++){
        outputStream.println(rand.nextInt(1001));
    }
    outputStream.close();
}catch(FileNotFoundException e){
    System.out.println("Problem with file output.");
}
```

### b.Read from the text file generated in a. Display all the integer and the largest integer.
```
try{
    Scanner sc = new Scanner(new FileInputStream("integer.txt"));
    int largest= Integer.MIN_VALUE;
    System.out.print("integer.txt: ");
    while(sc.hasNextInt()){
        int value = sc.nextInt();
        System.out.print(" "+value);
        if(value>largest){
            largest = value;
        }
    }
    sc.close();
    System.out.println();
    System.out.println("Largest: "+largest);
}catch(FileNotFoundException e){
    System.out.println("integer.txt was not found.");
}
```

### c.Store ten random integers within 0 to 1000 to a binary file name integer.dat.
```
Random rand = new Random();
try{
    ObjectOutputStream outputStream = new ObjectOutputStream(new FileOutputStream("integer.dat"));
    for(int i =0;i<10;i++){
        outputStream.writeInt(rand.nextInt(1001));
    }
    outputStream.close();
}catch(IOException e){
    System.out.println("Problem with file output.");
}
```

### d. Read from the binary file generated in a c. Display all the integer and the average.
```
try{
    ObjectInputStream inputStream = new ObjectInputStream(new FileInputStream("integer.dat"));
    int sum =0;
    int count =0;
    System.out.print("integer.dat: ");

    try{
        while(true){
            int value = inputStream.readInt();
            System.out.print(" "+value);
            sum +=value;
            count++;
        }
    }catch(EOFException e){
        //end of file reached
    }

    inputStream.close();
    System.out.println();
    System.out.printf("Average: %.2f%n", (double)sum/count);

}catch(FileNotFoundException e){
    System.out.println("integer.dat was not found.");

}catch(IOException e){
    System.out.println("Problem with file input.");

}
```

## Question 2 - Correct the error for the following statements.

### a. PrintWriter out = new PrintWriter(new FileOutputStream ("d:\data\matrix.txt"));
```
// Inside a String, \starts an escape sequence such as \n or \t; \d and \m are not escapes, so javac stops.
// Write each backslash twice, or use forward slashes, "d:/data/matrix.txt"
// The statement also needs a try/catch for FileNotFoundException, and the folder d:\data must exist at run time.
try {
    PrintWriter out = new PrintWriter(new FileOutputStream("d:\\data\\matrix.txt"));
    …
    out.close();
} catch (FileNotFoundException e) {
    System.out.println("Problem with file output");
}
```

### b.
```
try {
 PrintWriter out = new PrintWriter(new FileOutputStream("data.txt"));
 //Nothing is written,program only creates an empty data.txt or empties an existing one. 
 out.println("WIX1002");
 out.close();
} catch (FileNotFoundException e) {
 System.out.println("Problem with file output");
}
```

### c.
```
int num;
try{
    ObjectInputStream a =new ObjectInputStream(new FileInputStream("data.dat"));
    num = a.readInt();//Scanner does not have readInt,so read the binary data with ObjectInputStream.
    a.close();
}catch(FileNotFoundException e){
    System.out.println("data.dat was not found.");
}catch(IOException e){
    System.out.println("Problem with file input.");
}
```

### d.
```
try {
    ObjectOutputStream o = new ObjectOutputStream(new FileOutputStream("data.dat"));
    o.writeChar('A');//ObjectOutputStream has no print method,use writeChar
    o.close();
} catch (IOException e) {
    System.out.println("Problem with file output");
}
```

## Question 3. Write a program that convert a sentence into binary number (ASCII code 8 bit) and store it in a text file named data.txt. Then, read from the text file and display the sentence.
```
import java.util.Scanner;
import java.io.*;
public class convertBinary{
    public static void main(String args[]){

        Scanner sc = new Scanner(System.in);
        System.out.print("Enter a sentence: ");
        String line = sc.nextLine();

        for(int i=0;i<line.length();i++){
            if(line.charAt(i)>127){
                System.out.println("Only ASCII characters are allowed.");
                return;
            }
        }
        
        try{
            PrintWriter outputStream = new PrintWriter(new FileOutputStream("data.txt"));
            
            for(int i=0;i<line.length();i++){

                char c = line.charAt(i);
                
                // Convert the character into a binary string. Eg:'A' → 65 → 1000001
                String bits = Integer.toBinaryString(c); 

                while(bits.length()<8){
                    bits = "0"+bits;
                }

                outputStream.print(bits);

                if(i<line.length()-1){
                    outputStream.print(" ");//add a space between binary group
                }
            }

            outputStream.close();

        }catch(FileNotFoundException e){
            System.out.println("Problem with file output.");
            return;
        }
        

        try{
            Scanner inputStream = new Scanner(new FileInputStream("data.txt"));

            String result ="";

            while(inputStream.hasNext()){
                String bits = inputStream.next();
                int decimal = Integer.parseInt(bits,2);//convert the binary string into a decimal integer.
                char c = (char)decimal;// Convert the decimal value back into a character.
                result +=c;
            }

            inputStream.close();

            System.out.println("data.txt holds "+line.length()+" groups of 8 bits.");
            System.out.println("Sentence: "+result);

        }catch(FileNotFoundException e){
            System.out.println("data.txt was not found.");
        }
    }
}
```


        
