Named async lock

[Code](https://github.com/YaroslavBrichko/Lib/blob/master/AsyncLockRepository.cs)

Usage:
````C#
 private static readonly AsyncLockRepository<string> _lockRepository = new AsyncLockRepository<string>();
 
 async Task MyFunc()
 {
    string key = "myKey";
     using(var locker = await _lockRepository.TryGetLockAsync(key))
     {
         await Task.Delay(500);
     }
 }
````