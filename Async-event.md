[Source code](https://github.com/YaroslavBrichko/Lib/blob/master/EventHandlerAsync.cs)

Usage:
````C#
//declare event
event Func<object, EventArgs, System.Threading.Tasks.Task> MyEventAsync;

//register handler
...MyEventAsync += async(s,args) =>  await Task.Delay(500);

......
//fire event
 await MyEventAsync.InvokeAsync(this, e);

//dispose event
 EventHandlerAsyncHelper.DisposeEvents(ref MyEventAsync);

````