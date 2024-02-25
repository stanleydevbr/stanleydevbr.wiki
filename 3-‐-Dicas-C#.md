Padrão de declaração

Use padrões de declaração e tipo para verificar se o tipo de tempo de execução de uma expressão é compatível com um determinado tipo. Com um padrão de declaração, você também pode declarar uma nova variável local. Quando um padrão de declaração corresponde a uma expressão, essa variável recebe um resultado de expressão convertido.

Vantagens do uso de padrões de declaração:
* Eles podem tornar seu código mais legível e sustentável.
* Eles podem ajudá-lo a evitar erros causados por incompatibilidades de tipo.
* Eles podem ser usados para escrever código mais conciso e expressivo.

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