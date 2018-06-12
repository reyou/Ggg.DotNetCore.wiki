**AggregateException.Flatten Method**  
https://msdn.microsoft.com/en-us/library/system.aggregateexception.flatten(v=vs.110).aspx

**How to: Handle Exceptions Thrown by Tasks**  
https://msdn.microsoft.com/en-us/library/dd537614(v=vs.110).aspx

> To avoid having to iterate over nested AggregateException exceptions, you can use the Flatten method to remove all the nested AggregateException exceptions, so that the InnerExceptions property of the returned AggregateException object contains the original exceptions.

> This method recursively flattens all instances of AggregateException exceptions that are inner exceptions of the current AggregateException instance . The inner exceptions returned in the new AggregateException are the union of all the inner exceptions from exception tree rooted at the current AggregateException instance.


```
  try {
         task1.Wait();
      }
      catch (AggregateException ae) {
         foreach (var e in ae.Flatten().InnerExceptions) {
            if (e is CustomException) {
               Console.WriteLine(e.Message);
            }
            else {
               throw;
            }
         }
      }
```