One of powerful features of DTF Microservices if loading of the microservice (DTF orchestration) from configuration. The configuration contains in general following information:
* ActivityQNames
* OrchestrationQName
* InputArgument

Following XML shows an example of the configuration, which loads our text orchestration (microservice) and all of its activities:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Microservice xmlns:i="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.datacontract.org/2004/07/Daenet.DurableTask.Microservices">
  <ActivityConfiguration xmlns:d2p1="http://schemas.microsoft.com/2003/10/Serialization/Arrays" />
  <ActivityQNames xmlns:d2p1="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
    <d2p1:string>Daenet.DurableTaskMicroservices.UnitTests.Task1, Daenet.DurableTaskMicroservices.DotNetUnitTests, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null</d2p1:string>
    <d2p1:string>Daenet.DurableTaskMicroservices.UnitTests.Task2, Daenet.DurableTaskMicroservices.DotNetUnitTests, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null</d2p1:string>
  </ActivityQNames>
  <InputArgument xmlns:d2p1="http://schemas.datacontract.org/2004/07/Daenet.DurableTaskMicroservices.UnitTests" i:type="d2p1:TestOrchestrationInput">
    <d2p1:Counter>3</d2p1:Counter>
    <d2p1:Delay>1000</d2p1:Delay>
  </InputArgument>
  <IsSingletone>false</IsSingletone>
  <OrchestrationQName>Daenet.DurableTaskMicroservices.UnitTests.CounterOrchestration, Daenet.DurableTaskMicroservices.DotNetUnitTests, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null</OrchestrationQName>
  <OutputArgument i:nil="true" />
  <ServiceConfiguration i:nil="true" />
</Microservice>
```
To create configuration you can use any editor. However, sometimes creating of such configuration might be complex. If you want to simplify this, you can create this configuration automatically. In this case you will have to create a bit code.

First of all, create a method, which fully creates the microservice instance by code. Here is one example: 

```csharp
 private static Microservice getMicroService()
        {
            return new Microservice()
            {
                InputArgument = new TestOrchestrationInput()
                {
                    Counter = 3,
                    Delay = 1000,
                },

                OrchestrationQName = typeof(CounterOrchestration).AssemblyQualifiedName,

                ActivityQNames = new string[]
                {
                    typeof(Task1).AssemblyQualifiedName,
                    typeof(Task2).AssemblyQualifiedName,
                },
            };
        }
```
 
After all, you will have to serialize this instance to file, which is the needed configuration. Following code shows how to do this:

```csharp
   private static void xmlSerializeService(Microservice svc, string fileName)
   {
        using (XmlWriter writer = XmlWriter.Create(fileName, new XmlWriterSettings() { Indent = true }))
        {
                DataContractSerializerSettings sett = new DataContractSerializerSettings();
                DataContractSerializer ser = new DataContractSerializer(typeof(Microservice),
                    loadKnownTypes());
                ser.WriteObject(writer, (Microservice)svc);
        }
   }

 private static Type[] loadKnownTypes()
        {
            List<Type> types = new List<Type>();

            string[] patterns = new string[] { "*.dll", "*.exe" };

            foreach (var pattern in patterns)
            {
                Assembly asm = typeof(UtilsTests).Assembly;

                foreach (var type in asm.GetTypes())
                {
                    if (type.GetCustomAttributes(typeof(DataContractAttribute)).Count() > 0)
                    {
                        types.Add(type);
                        Trace.WriteLine(type);
                    }
                }
            }

            return types.ToArray();
        }
```
At the end, you will need a method, which invokes your methods **getMicroService** and **xmlSerializeService**.

```csharp
 public void SerializeXmlConfig(string fileName)
 {
            Microservice service = getMicroService();

            xmlSerializeService(service, GetPathForFile(fileName));
 }
```