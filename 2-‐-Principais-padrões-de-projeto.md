
# Principais padrões de projeto
O .NET Core oferece suporte a uma variedade de padrões de design, incluindo aqueles definidos pelo "Gang of Four" (GOF), que são padrões de design clássicos amplamente reconhecidos. Neste artigo, exploraremos alguns dos principais padrões do GOF em conjunto com exemplos práticos de implementação em .NET Core

## Padrão Factory Method
O padrão Factory Method é utilizado para encapsular a criação de objetos, permitindo que as subclasses escolham o tipo de objeto a ser instanciado. Isso promove a abstração e a flexibilidade do código.

Exemplo:

```csharp
// Produto abstrato
public abstract class Product
{
    public abstract void Display();
}

// Fábrica abstrata
public abstract class ProductFactory
{
    public abstract Product CreateProduct();
}

// Implementação concreta da fábrica e do produto
public class ConcreteProduct : Product
{
    public override void Display()
    {
        Console.WriteLine("Product created");
    }
}

public class ConcreteProductFactory : ProductFactory
{
    public override Product CreateProduct()
    {
        return new ConcreteProduct();
    }
}
```

## Padrão Singleton
O padrão Singleton garante que uma classe tenha apenas uma instância e fornece um ponto de acesso global a essa instância. É útil quando precisamos de uma única instância compartilhada em todo o aplicativo.

Exemplo:
```csharp
public class Singleton
{
    private static Singleton _instance;
    private static readonly object _lock = new object();

    private Singleton() { }

    public static Singleton Instance
    {
        get
        {
            lock (_lock)
            {
                if (_instance == null)
                {
                    _instance = new Singleton();
                }
                return _instance;
            }
        }
    }
}

```

## Padrão Observer
O padrão Observer é usado quando um objeto (sujeito) precisa notificar outros objetos (observadores) sobre mudanças em seu estado. Isso promove a desacoplação entre o sujeito e os observadores.

Exemplo:
```csharp
// Sujeito
public interface ISubject
{
    void Attach(IObserver observer);
    void Detach(IObserver observer);
    void Notify();
}

// Observador
public interface IObserver
{
    void Update(ISubject subject);
}

// Implementações concretas
public class ConcreteSubject : ISubject
{
    private List<IObserver> _observers = new List<IObserver>();

    public void Attach(IObserver observer)
    {
        _observers.Add(observer);
    }

    public void Detach(IObserver observer)
    {
        _observers.Remove(observer);
    }

    public void Notify()
    {
        foreach (var observer in _observers)
        {
            observer.Update(this);
        }
    }
}

public class ConcreteObserver : IObserver
{
    public void Update(ISubject subject)
    {
        Console.WriteLine("Observer notified of changes");
    }
}

```

## Padrão Adapter

O padrão Adapter é usado para permitir que duas interfaces incompatíveis trabalhem juntas. Ele converte a interface de uma classe em outra interface que o cliente espera. Isso é útil quando desejamos reutilizar uma classe existente com uma interface diferente.

Exemplo: 
Suponha que temos uma interface ITarget que representa a interface esperada pelo cliente, mas queremos adaptar uma classe existente Adaptee para trabalhar com essa interface

```csharp
// Interface esperada pelo cliente
public interface ITarget
{
    void Request();
}

// Classe existente que precisa ser adaptada
public class Adaptee
{
    public void SpecificRequest()
    {
        Console.WriteLine("Adaptee's SpecificRequest called");
    }
}

// Adaptador
public class Adapter : ITarget
{
    private readonly Adaptee _adaptee;

    public Adapter(Adaptee adaptee)
    {
        _adaptee = adaptee;
    }

    public void Request()
    {
        _adaptee.SpecificRequest();
    }
}

// Uso do adaptador
class Program
{
    static void Main(string[] args)
    {
        Adaptee adaptee = new Adaptee();
        ITarget target = new Adapter(adaptee);
        target.Request(); // Chamada do método adaptado
    }
}

```

## Padrão Chain of Responsibility

O padrão Chain of Responsibility é usado para criar uma cadeia de objetos que possam tratar uma solicitação. Cada objeto na cadeia tem a oportunidade de tratar a solicitação ou passá-la para o próximo objeto na cadeia. Isso permite que vários objetos tenham a chance de processar uma solicitação sem que o remetente saiba qual objeto a está tratando.

Exemplo: 
Suponha que queremos implementar uma cadeia de manipuladores para processar solicitações de compra, onde cada manipulador tem um limite de autorização.

```csharp
// Handler abstrato
public abstract class Approver
{
    protected Approver _nextApprover;

    public void SetNextApprover(Approver nextApprover)
    {
        _nextApprover = nextApprover;
    }

    public abstract void ProcessRequest(Purchase purchase);
}

// Implementação concreta do manipulador
public class Manager : Approver
{
    public override void ProcessRequest(Purchase purchase)
    {
        if (purchase.Amount <= 1000)
        {
            Console.WriteLine($"{nameof(Manager)} approved request for {purchase.Product} costing {purchase.Amount}");
        }
        else if (_nextApprover != null)
        {
            _nextApprover.ProcessRequest(purchase);
        }
    }
}

// Uso da cadeia de responsabilidade
class Program
{
    static void Main(string[] args)
    {
        Approver manager = new Manager();
        Approver director = new Director();

        manager.SetNextApprover(director);

        Purchase purchase = new Purchase { Product = "Laptop", Amount = 1500 };
        manager.ProcessRequest(purchase);
    }
}

```
