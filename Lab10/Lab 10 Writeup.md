# Code
```
import java.util.concurrent.Semaphore;
class FooBar {
    private int n;
    private Semaphore s1;
    private Semaphore s2;

    public FooBar(int n) {
        this.n = n;
        s1 = new Semaphore(1);
        s2 = new Semaphore(0);
    }

    public void foo(Runnable printFoo) throws InterruptedException {
        
        for (int i = 0; i < n; i++) {
        	// printFoo.run() outputs "foo". Do not change or remove this line.
            s1.acquire();
        	printFoo.run();
            s2.release();
        }
    }

    public void bar(Runnable printBar) throws InterruptedException {
        
        for (int i = 0; i < n; i++) {
            // printBar.run() outputs "bar". Do not change or remove this line.
            s2.acquire();
        	printBar.run();
            s1.release();
        }
    }
}
```
# Description
The goal for this problem was to print the word "foobar" a certain number of times (specified by n), given a function that prints "foo" and another function that prints "bar" each running n times. 
Without modifying the code, this results in the wrong result, as the foos and bars are not in alternating order. 
In order to force the threads of execution to alternate, I created two Semaphore objects. 
Inside foo(), I disable one Semaphore, print foo, and activate the other. In bar(), I reverse this while printing bar instead of foo. 
This prevents the race condition as each thread of execution is activated in the code to print foo and bar in alternating order. 
# Time and Space Complexity
The time complexity of this solution is O(n), where n is the number of times "foobar" is printed. 
Activating and deactivating the Semaphores and printing words are both separate from the input size, and the functions foo() and bar() each run n times. 

The space complexity is O(1), since the number of Semaphores is unrelated to n and will always be 2. 
