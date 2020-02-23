Every call coming while the previous one executing won't be queued and skipped.

Usage:
````C#
AsyncLockOneTimeActionManager<bool> _actionSynch = new AsyncLockOneTimeActionManager<bool>();
bool result = await _actionSynch.OneTimeActionAsync( async()=> {
   await Task.Delay(500);
   return true;
  });
}
````