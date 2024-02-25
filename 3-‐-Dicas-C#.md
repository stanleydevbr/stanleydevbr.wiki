## Padrão de declaração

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

## 'MinBy' ou 'MaxBy' .NET 6
Use 'MinBy' ou 'MaxBy' em vez de ordenar e tomar 'Primeiro' ou 'Último'

LINQ MinBy e MaxBy são métodos de extensão que permitem localizar o elemento mínimo ou máximo em uma sequência com base em uma propriedade especificada. Eles foram introduzidos no .NET 6.

Simplifique a expressão LINQ usando MinBy ou MaxBy em vez de ordenar e tomar 'Primeiro' ou 'Último'

As vantagens de usar o LINQ MinBy e MaxBy:
* São mais concisos e fáceis de ler.
* Eles são mais eficientes, pois não precisam classificar toda a sequência.
* Eles podem ser usados com qualquer tipo de sequência, incluindo sequências de objetos.

.NET 5
```csharp
var cheapest = cars.OrderBy(c => c.Price).First();
var priciest = cars.OrderByDescending(c => c.Price).First();
```

.NET 6
```csharp
var cheapest = cars.MinBy(c => c.Price);
var priciest = cars.MaxBy(c => c.Price);
```