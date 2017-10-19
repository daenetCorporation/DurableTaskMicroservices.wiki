```csharp
Daenet.DurableTaskMicroservices.Host.Host host = new Daenet.DurableTaskMicroservices.Host.Host();

host.StartServiceHost(Path.Combine(AppContext.BaseDirectory, "TestConfiguration"));

Thread.Sleep(int.MaxValue);
```