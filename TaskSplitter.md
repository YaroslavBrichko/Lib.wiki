[Code](https://github.com/YaroslavBrichko/Lib/blob/master/TaskSplitter.cs)

````C#
    [TestFixture]
    public class TaskSplitterTestMethods
    {
        [Test]
        [TestCase(44,5,9)]
        [TestCase(44, 50, 1)]
        [TestCase(50, 5, 10)]
        [TestCase(11, 3, 4)]
        public void TaskSplitterChunkTest(int colLengt,int chunkLengt,int expectedTasks)
        {
            var collection = new List<int>(colLengt);
            for(int i=0;i< colLengt; i++)
            {
                collection.Add(i);
            }

            var splitter = new TaskSplitterTest<int>(collection, chunkLengt);

            Assert.AreEqual(expectedTasks, splitter.CountOfTasks);
        }

        [Test]
        public void TaskSplitterChunkResultTest()
        {
            int colLengt = 12;
            int chunkLengt = 5;

            var collection = new List<int>();
            for (int i = 0; i < colLengt; i++)
            {
                collection.Add(i);
            }
            List<int> results = new List<int>();

            var splitter = new TaskSplitter<int>(collection, chunkLengt);
            splitter.Split((chunks) =>
            {
                int first = chunks.First();
                lock(results)
                   results.Add(first);
                return Task.CompletedTask;
            });

            CollectionAssert.AreEqual(results, new[] {0,5,10 });
        }

        class TaskSplitterTest<T> : TaskSplitter<T>
        {
            public TaskSplitterTest(IReadOnlyCollection<T> col,int maxLenOfChunk)
                : base(col,maxLenOfChunk)
            {

            }

            public int CountOfTasks { get { return base._finalCountOfTasks; } }
        }

    }
````