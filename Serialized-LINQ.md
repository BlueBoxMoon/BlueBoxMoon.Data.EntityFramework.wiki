# Serialized LINQ

Concept comes from this project: https://github.com/esskar/Serialize.Linq

The idea is, take an expression, such as `Func<Person, bool>` and serialize it into JSON to be stored in the database. Later, this expression is deserialized back into a delegate that can be called on objects to determine if they match the query.

```
var expr = ( Expression<Func<Person, bool>> ) ( p => p.LastName == "Smith" && p.FirstName.StartsWith( "Bo" ) );
```

The above can be serialized into the database and then later deserialized into a generic `Delegate`. Calling it can be done as:

```
Person person = new Person();
Delegate exprDelegate = GetDelegateExpression( jsonText );
bool matches = exprDelegate.DynamicInvoke( person );
```

This takes some processing time (not much, but some). However, that is only necessary if we don't know the type. Since we do, we can call it instead like this.

```
Person person = new Person();
Delegate exprDelegate = GetDelegateExpression( jsonText );
Func<Person, bool> fn = ( Func<Person, bool> ) exprDelegate;
bool matches = fn( person );
```

Calling it this way is about 10x faster than the `DynamicInvoke` method above. But again, it does require that we know the type at compile time. This does work for generics. For example, the following would also work.

```
public bool IsMatch<T>( T entity, string jsonText )
{
    Delegate exprDelegate = GetDelegateExpression( jsonText );
    Func<T, bool> fn = ( Func<T, bool> ) exprDelegate;
    return fn( person );
}
```

Now, the JSON produced is not small. A simple query can take up around 1.7KB. But since we can cache the `Delegate` and not have to keep loading it from the database every time, that isn't too much of an issue. Also, we aren't going to be storing thousands of these so it's not like on-disk space is a concern.

## Timings

For a timing test, I ran the two calling methods above along with a "hard coded" comparison. Essentially, I timed the following loops.

```
for ( int i = 0; i < 10000; i++ )
{
    var r = exprDelegate.DynamicInvoke( person );
}

for ( int i = 0; i < 10000; i++ )
{
    var r = fn( person );
}

for ( int i = 0; i < 10000; i++ )
{
    var r = person.LastName == "Smith" && person.FirstName.StartsWith( "Bo" );
}
```

The dynamic expressions for the first two loops were the same as the "hard coded", it had just been serialized into JSON and then deserialized first. The `person` object had the values of `FirstName = "Bob"` and `LastName = "Smith"`, thus ensuring both conditions were checked. Here are the results, remember this is doing each comparison 10,000 times.

| Method | 10,000 comparisons | per-comparison |
|--|--|--|
| DynamicInvoke | 17.9168ms | 0.00179168ms |
| Func<Person, bool> | 1.6114ms | 0.00016114ms |
| Hard Coded | 1.5253ms | 0.00015253ms |

Basically, the `Func<Person, bool>` method is nearly as fast as having hard coded the comparison. This speaks volumes to just how fast LINQ expression are. The `DynamicInvoke` method, as you can see, is 11x slower. But even then, we are talking about such a small amount of time. It realistic terms, I would expect this comparison to be run on at most 50 items because I would expect to have some sort of pre-filtering going on (i.e. filter by all items that are related to `Person` first).

If we assume that we can do a pre-filter and then only run `DynamicInvoke` on 50 items, then we are talking about 0.089ms of time to filter those 50 items. And this lets us do a pretty advanced filtering, not limiting ourselves to a simple "if property X is Y, then match".