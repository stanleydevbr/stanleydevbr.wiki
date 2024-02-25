Declaração de padrões

Errado:
```csharp
if ((person != null)) && person is Student))
{
   var student = (Student) person;
   var grade = student.Grade;
   Console.WriteLine($"Student grade: {grade}");
}
```
Certo:
```csharp
if (person is Student student)
{
   var grade = student.Grade;
   Console.WriteLine($"Student grade: {grade}");
}
```