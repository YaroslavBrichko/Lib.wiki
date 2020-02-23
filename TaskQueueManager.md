 [Code](https://github.com/YaroslavBrichko/Lib/blob/master/TaskQueueManager.cs)

````C#
[TestFixture]
    public class TaskQueueManagerTestMethods
    {
        [Test]
        public void TaskQueueManagerTest()
        {
            int maxTaskCount = 30;
            TaskQueueManager<string, int> manager = null;
            Handler handler = new Handler();
            Assert.DoesNotThrow(() => manager = new TaskQueueManager<string, int>(true, handler));
            var task = manager.Run();

            Assert.DoesNotThrowAsync(async () =>
            {
                Parallel.For(0, maxTaskCount, (i) =>
                {
                    manager.PushTask($"{i}", i);
                    int id = 0;
                    Assert.IsTrue(manager.TryGetData($"{i}", out id));
                });

                await Task.Delay(1000);
            });


            Assert.DoesNotThrow(() => manager.Cancel());
            Assert.DoesNotThrow(() => task.Wait());

            Assert.AreEqual(handler.CompletedTasks.Count, maxTaskCount);
            //thre was no duplicated tasks
            Assert.IsTrue(handler.FailedTasks.IsEmpty);

            int idata = 0;
            Assert.IsFalse(manager.TryGetData(idata.ToString(), out idata));
        }

        class Handler : ITaskHandler<string, int>
        {
            public ConcurrentDictionary<string, int> CompletedTasks { get; } = new ConcurrentDictionary<string, int>();
            public ConcurrentDictionary<string, int> FailedTasks { get; } = new ConcurrentDictionary<string, int>();
            void ITaskHandler<string, int>.HandleTask(string key, int value)
            {
                if(!CompletedTasks.TryAdd(key,value))
                {
                    FailedTasks.TryAdd(key, value);
                }
            }
        }
    }
````