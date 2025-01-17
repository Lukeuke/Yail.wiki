```csharp
package test

pub struct Point {
    var x i32;
    var z i32;
    var y i32;
}

package main

pub struct Point {
    var x i32;
    var y i32;
}

var p = new test::Point(); // call to different package struct
p.z = 2;

print(p.z);
```