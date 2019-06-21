## Description

An omnitree is an N-D spacial partitioning tree (SPT). It allows sorting along multiple dimensions. An SPT works by continually dividing spaces so that massive culling can be performed based on the spacial groupings.

The maximum number of children any node will have in an SPT is equal to 2 ^ N where "N" is the number of dimensions the tree is sorting on. Here is a table showing the maximum number of child nodes per sorting dimensions:

| Dimensions | Max # Children Or Node |
|-|-|
| 1 | 2 ^ 1 = 2 |
| 2 | 2 ^ 2 = 4 |
| 3 | 2 ^ 3 = 8 |
| 4 | 2 ^ 4 = 16 |
| ... | ... |

## Visualizations

#### 1 Dimensional

![](http://towelcode.com/wp-content/uploads/2019/04/Omnitree-1D-Visualization-1.svg)

#### 2 Dimensional

![](http://towelcode.com/wp-content/uploads/2019/04/Omnitree-2D-Visualization.svg)

## Code Examples

<details>
 <summary><strong>1 Dimensional</strong></summary>
<p>

```csharp
public class Employee
{
    public string FirstName;
    public string LastName;
    public DateTime DateOfBirth;
    public DateTime StartDate;
}

// construction
IOmnitreePoints<Employee, string> omnitree = new OmnitreePointsLinked<Employee, string>(
    (Employee employee, out string firstName) => { firstName = employee.FirstName; });

// adding
omnitree.Add(new Employee()
{
    FirstName = "Dixie",
    LastName = "Normous",
    DateOfBirth = new DateTime(2000, 8, 30),
    StartDate = new DateTime(2010, 5, 7),
});

omnitree.Add(new Employee()
{
    FirstName = "Harry",
    LastName = "Cox",
    DateOfBirth = new DateTime(1990, 3, 15),
    StartDate = new DateTime(2013, 8, 20),
});

// spacial querying
// print all the employees with first names from "A" to "F"
omnitree.Stepper(employee => Console.WriteLine(employee.FirstName), "A", "F");

// removing
omnitree.Remove("F", "Z");
```
 
</p>
</details>

<details>
 <summary><strong>2 Dimensional</strong></summary>
<p>

```csharp
public class Employee
{
    public string FirstName;
    public string LastName;
    public DateTime DateOfBirth;
    public DateTime StartDate;
}

// construction
IOmnitreePoints<Employee, string, string> omnitree = new OmnitreePointsLinked<Employee, string, string>(
    (Employee employee, out string firstName, out lastName) =>
	{
		firstName = employee.FirstName;
		lastName = employee.LastName;
	});

// adding
omnitree.Add(new Employee()
{
    FirstName = "Dixie",
    LastName = "Normous",
    DateOfBirth = new DateTime(2000, 8, 30),
    StartDate = new DateTime(2010, 5, 7),
});

omnitree.Add(new Employee()
{
    FirstName = "Harry",
    LastName = "Cox",
    DateOfBirth = new DateTime(1990, 3, 15),
    StartDate = new DateTime(2013, 8, 20),
});

// spacial querying
// print all the employees with first names from "A" to "F" and last names from "J" to "" 
omnitree.Stepper(employee => Console.WriteLine(employee.FirstName),
	"A", "F",
	"J", "Z");

// removing
omnitree.Remove(
	"F", "Z",
	"A", "J");
```

</p>
</details>