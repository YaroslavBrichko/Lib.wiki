[Source code](https://github.com/YaroslavBrichko/Lib/blob/master/AsyncLockManager.cs)

Example Usage
````C#   
 AsyncLockManager loadSync = new AsyncLockManager();
 using (IDisposable disposable = await  loadSync.GetLockAsync())
 {
       Console.WriteLine($"Thread {id} got started");
       await Task.Delay(500);
       Console.WriteLine($"Thread {id} finished");
 }
````
