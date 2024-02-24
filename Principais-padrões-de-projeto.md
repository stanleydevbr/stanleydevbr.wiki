# Principais padrões de projeto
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


