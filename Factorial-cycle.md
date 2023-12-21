```markdown
# FactorialCycle

This Java class calculates the factorial of a given number using a loop.

## Usage

To use the `factorial` method, provide an integer as the input parameter. It will return the factorial of the input number.

### Example

```java
public class FactorialCycle {
    public static void main(String[] args) {
        System.out.println(factorial(9));
    }

    private static int factorial(int i) {
        var result = 1;
        for (int j = 1; j <= i; j++) {
            result *= j;
        }
        return result;
    }
}
```
```
