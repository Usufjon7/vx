# 1 Recursion in fuksion xast ki fuksion dar drini xdsh xdsha vizivat mekuna
# 2 Recursion boyad shart doshta boshad na bosham kor namekunad

# 3 Closure in yak funksiya xast ki dar daruni xdsh funksiya mesozad 

``` js
function
``` function cl4(a) {
  let cnt=0
  
  return (b) => {
    cnt+=a
  return cnt+b
  }
}

let kk1=cl4(5)
console.log(kk1(10));
console.log(kk1(10));


function rec2(a,b) {
  if(b==0) {return 1}

  return a*rec2(a,b-1)
  
}
console.log(rec2(2,3));
```


Brushstroke Arrow Rapid Curved Long
www.softclub.tj

Recursion is a fundamental programming concept involving a function repeatedly calling itself
until it reaches a specific end condition. It's like a puzzle where you keep breaking the problem
into smaller pieces until you solve it.

What is Recursion ?

For example, consider a function that calculates the factorial of a given number. The
factorial of a number is the product of all the positive integers from 1 to that number.
For example, the factorial of 5 is 5 x 4 x 3 x 2 x 1, which equals 120.

In this example, the factorial() function calls itself with n - 1 until it reaches
the base case of n == 1. Once the base case is reached, the function starts
returning values back up the call stack until the original call is completed
and returns the final result.

# Example of working recursion

In this example, the factorial() function calls itself with n - 1 until it reaches the base case of n == 1. Once the base case is
reached, the function starts returning values back up the call stack until the original call is completed and returns the final
result.

#A recursive function function must have a condition to stop calling itself. Otherwise function is
called indefinetelly.

Once the condition is met, the function stops calling itself. This called the base condition

First, you need a base condition num === 0.

You also need the recursive call
findFactorial(num - 1) to ensure the number
keeps reducing at each call when you pass a
new parameter of n-1.

Then you multiply the result with the previous
number num * findFactorial(num - 1) until the
base condition is met.



www.softclub.tj

Closure

Closure is the combination of a function bundled together (enclosed) with references to its
surrounding state (the lexical enviroment). In other words a closure gives you access to an
outer functions scope from an inner function

A closure is a function that remembers its outer variables and
can access them. In some languages, this is not possible, or
the function must be written in a special way to create a
closure.



www.softclub.tj

Closure

Closure is the combination of a function bundled together (enclosed) with references to its
surrounding state (the lexical enviroment). In other words a closure gives you access to an
outer functions scope from an inner function

A closure is a function that remembers its outer variables and
can access them. In some languages, this is not possible, or
the function must be written in a special way to create a
closure.