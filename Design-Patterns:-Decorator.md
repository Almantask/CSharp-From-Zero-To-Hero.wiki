# Decorator

## Problem

Have you ever had a need to stack behaviour to an existing implementation? For example, imagine there are 3 behaviours: A, B, C with the same definitions. You need to do a mix of them: either A or B or C or AB or AC or BC or ABC. In fact, the order itself matters too.We might seem like a nice solution to this problem. We could have a class C, inheriting class B, inheriting class A, overriding the same method and adding behaviour on top. But, when we need to make a slightly different combo (A with C, but not with B)- we will fail miserably with inheritance because we will end up with dozens of classes.

But there is another, better way.

## Decorator

Decorator is a structural design pattern which aims to **add additional behaviour** to an **existing** class **without modifying it**. The most basic decorator looks like this:

```cs
// To be decorated.
public interface ILogger
{
  void Log(string text);
}

public class ConsoleLogger : ILogger
{
  public void Log()
  {
    // Log to console.
  }
}

// Decorator
public class LoggerToDb: ILogger
{
  // Decoratee = original interface implementations + other decorators.
  private readonly ILogger _logger;
  public LoggerToDb(ILogger logger)
  {
    _logger = logger;
  }

  public void Log(string text)
  {
    // We do the same as the decorated...
    _logger.Log(text);
    // ... and a little more.
    LogToDb(text);
  }

  private void LogToDb(string text)
  {
    // log to db.
  }
}
```

Key semantic parts in the decorator are:
- Has a component of decorated behaviour;
- Component of decorator behaviour and decorator itself both implement the same interface.