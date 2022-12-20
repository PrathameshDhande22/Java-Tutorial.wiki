# Hello World (Tutorial 1)

<p align='justify'> 

In This Tutorial we will learn about some basics of java and **Hello World Program** in java.
</p>

***
## Comments :
Comments are Essential in any Programming.
1. Single Line comments : 
```
// 
```

2. Multi Line Comments :
```
/*
*
*/
```

3. Docstring Comments :
```
/**
*
*
*/
```

***
## Structure of Java Program 

**Filename :** <br/>
tutorial1.java
```
class tutorial1 {
    public void main(String[] args){
        //code
    }
}
```

See the Structure in this class `tutorial1` should be the name of your file. <br/>
`public void main(String[] args){}` is the main method of the program It should be included in every java program like in **C** Program we write the code in `main()` function.<br/>
`public` is the access modifier, `void` is the datatype of the method and `main()` is the name of the method, `String[] args` are the parameter passed to the main method.

***
## Hello World Program :
```
public class Tut1 {
	public static void main(String[] args) {
		System.out.println("Hello World");
	}
}
```
**Output :** <br/>
Hello World

***
## Running Java file 

It's Recommended to use IDE for java Like Eclipse, Intellij, Bluej, VSCode Editor and etc.

## Running Java File in CMD (Command Prompt)
```
javac filename.java
```
<p align='justify'>

If no Error then the file is compiled Successfully without any error.<br/>
If any error comes then correct the error then try the command again.<br/>
**After Compilation** run this command. </p>
```
java filename
```
To run the compiled class file.

***
## Reference : [Click Here](https://github.com/PrathameshDhande22/Java-Tutorial/blob/main/src/tutorial/Tut1.java)

 
