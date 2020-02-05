# Set up client instance
**BasRemoteClient** implements the `IDisposable` interface. This means that you can use **using** operator with an instance of this class. On disposing client closes _WebSocket_ connection and terminate _FastExecuteScript_ process. Quick example for setup:
```csharp

using System;
using System.Threading.Tasks;
using BASRemote;

namespace BASRemoteExample
{
    internal static class Program
    {
        private static async Task Main()
        {
            using (var client = new BasRemoteClient(new Options {ScriptName = "AnyScriptName"}))
            {
                await client.StartAsync();
                // Perform any actions here.
                Console.ReadKey();
            }
        }
     }
}
```
**Options** class contains properties that must be specified for working. The name of the script is required.
Login and password can not be specified only if the script is free and everyone can access it.

You can work with RemoteClient only after it will be initialized. I.e you must call StartAsync() before run functions, create threads etc.
