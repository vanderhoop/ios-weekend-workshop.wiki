###Objective C's Roots

What is an object? What is a C `struct`? What would we do without them?

```c
struct Tree {
    int age;
    float height;
    float trunkDiameter;
    float canopyDiameter;
}; // Height and diameters expressed in meters, age in years

int main(int argc, char * argv[])
{
    struct Tree tree;
    tree.age = 5;
    tree.height = 10.75f;
    tree.trunkDiameter = 0.5f;
    tree.canopyDiameter = 5.0f;
    
    printf("The tree is %.2f meters high and %i years old.\n", tree.height, tree.age);
    
    return 0;
}
```

Note: this code snippet is from the `CommandTool` project in this [repo](https://github.com/alfiehanssen/ios-weekend-workshop).
