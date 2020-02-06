# Run functions with client

If you want to run the function, and you do not need to control the lifetime of the threads, use **BasRemoteClient** instance for this.

There are two possible ways to start - synchronous and asynchronous. 
In the case of the asynchronous version, the task will be launched, which will end immediately after receiving the result or error from function. This is very convenient since you can run tasks not only sequentially, but also in parallel. 
Take a look at examples

## Single function call
```csharp
using (var client = new BasRemoteClient(new Options {ScriptName = "TestRemoteControl"}))
{
    await client.Start();

    // Call one function and get the result.
    var result = await client.RunFunction("GoogleSearch", new Params
    {
        {"Query", "cats"}
    });
    
    System.Console.ReadKey();
}
```
## Handle errors
```csharp
try
{
    var result = await client.RunFunction("NotExistingFunction", Params.Empty);
}
catch (FunctionException ex)
{
    Console.WriteLine(ex.Message);
}
```