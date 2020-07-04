## Codeblock
**Anonymous CodeBlocks**
```java
public class AnonymousCodeBlocks {
	
	{
		System.out.println("Anonymous Code Blocks");
	}
	
	public AnonymousCodeBlocks() {
		super();
		System.out.println("Constructor");
	}

	public static void main(String arg[]){
		AnonymousCodeBlocks block = new AnonymousCodeBlocks();
	}
}
```
Salida
```
Anonymous Code Blocks
Constructor
```
**Named CodeBlock**
```Java
public class NamedCodeBlock {

	public static void main(String[] args) {
		int var1 = 10;
		int var2 = 12;

		codeblock: {
			if (var1 < 0) {
				break codeblock;
			}
			if (var2 < 0) {
				break codeblock;
			}
			System.out.println(var1 + var2);
		}

	}

}
```
[What are Java code blocks and how to use them](https://medium.com/datadriveninvestor/what-are-java-code-blocks-and-how-to-use-them-f0df15873fb6)