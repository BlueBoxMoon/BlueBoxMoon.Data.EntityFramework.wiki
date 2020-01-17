# Method Performance

I run into this question a lot when trying to decide what options I have for callbacks and things like that. I end up building and running this type of test multiple times over the years so finally decided to just document it so I don't have to keep re-inventing the wheel each time I need to check these numbers.

In this most recent case, the idea was with EF Core to have a `SaveChanges()` method that would let the application register pre-save and post-save methods to be called. So the question was, would I see a noticeable drop in performance over a simple `Action` callback vs a instantiating a class with overridden methods that provide the `PreSave()` and `PostSave()` methods. Following that rabbit trail I then wondered what kind of performance drop I would see if I extended that to using dependency injection when instantiating those classes.

## The tests

Each of the below tests end up calling a method that takes one integer parameter, calls `Math.Pow( value, 5 )` on that parameter and then returns the result. Thus the numbers represent more than just this call but I wanted to be sure the compiler didn't optimize the method completely out of the executable.

Note that the sample code snippets are not byte-for-byte matches for the actual test, but are close enough to give you an idea of how the test was performed. The full code for the test program can be found at the end.

For the purpose of the numbers described, the `count` variable is 1,000,000 - meaning each method call test happens 1 million times. For my purposes, the scoped tests are a single scope for all million runs. The reason being you are not normally creating a scope _just_ for the purpose of doing a call. You should be using the existing scope you are operating in 99.999999% of the time.

**Direct Call**

This just simply calls a method in the same class, it's probably the most basic method call you can do.

```cs
for ( int i = 0; i < count; i++ )
{
    GetValue( i );
}
```

**Indirect Call**

This calls that same method via an `Func`, this making it an indirect call.

```cs
Func<int, int> fn = GetValue;
for ( int i = 0; i < count; i++ )
{
    fn( i );
}
```

**Direct Instantiation Call**

This instantiates a "hard coded" class and calls a method on it.

```cs
for ( int i = 0; i < count; i++ )
{
    new TestClass().GetValue( i );
}
```

**Direct Scoped Instantiation Call**

This instantiates a "hard coded" class and passes a pre-initialized class to the constructor, and then calls a method on it.

```cs
var directScopedEmpty = new EmptyClass();
for ( int i = 0; i < count; i++ )
{
    new ScopedTestClass( directScopedEmpty ).GetValue( i );
}
```

**Direct Transient Instantiation Call**

This instantiates a "hard coded" class and passes a new instance of another class to the constructor, and then calls a method on it.

```cs
for ( int i = 0; i < count; i++ )
{
    new TransientTestClass( new TransientEmptyClass() ).GetValue( i );
}
```

**Indirect Instantiation Call**

Instantiates a class implementing an interface via its `Type`, then calls a method on it.

```cs
var indirectType = typeof( TestClass );
for ( int i = 0; i < count; i++ )
{
    ( ( ITest ) Activator.CreateInstance( indirectType ) ).GetValue( i );
}
```

**Indirect Scoped Instantiation Call**

Instantiates a class implementing an interface via its `Type` and passes a pre-initialized class to its constructor, then calls a method on it.

```cs
var indirectScopedtype = typeof( ScopedTestClass );
var indirectScopedEmpty = new EmptyClass();
for ( int i = 0; i < count; i++ )
{
    ( ( ITest ) Activator.CreateInstance( indirectScopedType, indirectScopedEmpty ) ).GetValue( i );
}
```

**Indirect Transient Instantiation Call**

Instantiates a class implementing an interface via its `Type` and passes a new instance of an empty class to its constructor, then calls a method on it.

```cs
var indirectTransientType = typeof( TransientTestClass );
for ( int i = 0; i < count; i++ )
{
    ( ( ITest ) Activator.CreateInstance( indirectTransientType, new TransientEmptyClass() ) ).GetValue( i );
}
```

**Injection Instantiation Call**

Instantiates a class via dependency injection and then calls its method.

```cs
var injectionType = typeof( TestClass );
for ( int i = 0; i < count; i++ )
{
    ( ( ITest ) ActivatorUtilities.CreateInstance( serviceProvider, injectionType ) ).GetValue( i );
}
```

**Injection Scoped Instantiation Call**

Instantiates a class via dependency injection that takes a scoped parameter and then calls its method.

```cs
var injectionScopedType = typeof( ScopedTestClass );
var serviceProvider = new ServiceCollection().AddScoped<IEmpty, EmptyClass>().BuildServiceProvider();
for ( int i = 0; i < count; i++ )
{
    ( ( ITest ) ActivatorUtilities.CreateInstance( serviceProvider, injectionScopedType ) ).GetValue( i );
}
```

**Injection Transient Instantiation Call**

Instantiates a class via dependency injection that takes a transient parameter and then calls its method.

```cs
var injectionTransientType = typeof( TransientTestClass );
var serviceProvider = new ServiceCollection().AddTransient<IEmpty, TransientEmptyClass>().BuildServiceProvider();
for ( int i = 0; i < count; i++ )
{
    ( ( ITest ) ActivatorUtilities.CreateInstance( serviceProvider, injectionTransientType ) ).GetValue( i );
}
```


## Testing Setup

The tests were performed on a 13-inch, 2018, Four Thunderbolt 3 Ports MacBook Pro. It was equipped with a 2.3GHz Quad-Core Core i5 processor with 16GB of RAM (not that RAM matters for this).

Tests are setup to only use a single-thread as we are really interested in the per-call speed, so multi-threaded doesn't make sense for our use. The binary was built in Release mode.

I tried changing various parameters and really didn't get any results. Among the things I tried changing:

* Number of iterations per test.
* Debug vs Release (rather surprised this had very little impact).
* Forcing garbage collection with pause between tests.

## Results

```text
Testing Direct Call... Total 22ms (0.023ns per call)
Testing Indirect Call... Total 24ms (0.024ns per call)

Testing Direct Instantiation Call... Total 33ms (0.034ns per call)
Testing Direct Scoped Instantiation Call... Total 31ms (0.031ns per call)
Testing Direct Transient Instantiation Call... Total 36ms (0.037ns per call)

Testing Indirect Instantiation Call... Total 85ms (0.086ns per call)
Testing Indirect Scoped Instantiation Call... Total 699ms (0.699ns per call)
Testing Indirect Transient Instantiation Call... Total 668ms (0.669ns per call)

Testing Injection Instantiation Call... Total 430ms (0.431ns per call)
Testing Injection Scoped Instantiation Call... Total 618ms (0.619ns per call)
Testing Injection Transient Instantiation Call... Total 558ms (0.559ns per call)
```

### Basic Call Results

The **Direct Call** test is the fastest, no surprise there. What was a bit surprising is the fact that the **`Indirect Call** test was, for all intents and purposes, just as fast. Each call took only 1 thousandth of a nanosecond longer.

### Direct Instantiation Results

Again, these test were all within a few thousands of a nanosecond of each other. I found it strange that the **Direct Scoped Instantiation Call** test was faster than the **Direct Instantiation Call** test. Meaning, it was faster to pass a parameter to the constructor than it was to call a constructor without parameters. I couldn't find any bugs in my test code and I ran it a dozen times and each time the results were the same

Compared to the previous test group, these tests took about an extra hundredth of a nanosecond. Meaning, it took about 0.01 nanoseconds to instantiate the class. Considering the actual call of an essentially empty test method was 0.02 nanoseconds, that's not bad at all.

### Indirect Instantiation Results

This is where we start seeing some larger numbers (relatively speaking). The **Indirect Instantiation Call** test took an extra 0.05 nanoseconds per call over direct instantiation. That is pretty much expected since it has to do some additional logic via reflection to find the class to instantiate.

However, the **Scoped** and **Transient** variations each took around 0.6 nanoseconds longer. That means there is a lot more overhead with reflection in using a non-default (empty) constructor. The **Transient** variation took less time than the **Scoped** variation which doesn't make sense, but again I ran the test multiple times and always got the same results.

Overall, this means that if you use `Activator.CreateInstance` you are at most adding 0.6ns per call. If the `Type` takes no parameters in the constructor then you are only talking about 0.05 additional nanoseconds. My takeaway from this part of the test is that if I am going to use this format, I would probably use the default constructor without parameters and then have the interface include any properties that I would otherwise pass to the constructor so I can set them before calling the methods. Or possibly a `Prepare( ... )` method that acts as the replacement for the constructor parameters.

### Injection Instantiation Calls

These numbers surprised me again. Our best-case scenario is still the constructor with no parameters, but it adds an additional 0.35 nanoseconds per call over the indirect variations. However, the **Scoped** and **Transient** calls were actually faster than the indirect variations. My only guess here is that maybe the injection methods have better caching or something.

## Final Thoughts

Lets take a look at our best case, **Direct Call**, vs our worst case, **Indirect Scoped Instantiation**. Over a million calls we go from 22ms to 699ms. An increase of nearly 680ms, yikes that is a huge overhead.

Or is it?

Remember we ran these tests 1 _million_ times. Remember that my original use case was inside the `SaveChanges()` call. How often do I expect that method to be called? Let's assume it's a pretty active server application. 200 users are actively using the site causing around 2,000 database saves per second. This would probably imply that each user is loading a page (which causes changes) every 2-3 seconds and each page load causes multiple `SaveChanges()` to run. Meaning we are probably over-estimating the usage. But lets go with these numbers.

Now I might have more than one of these callbacks registered and each one needs to run, so lets say we have 5 callbacks registered, meaning each `SaveChanges()` would instantiate and call these methods 5 times.

Okay, so 2,000 database saves per second, times 5 calls per save is 10,000 instantiations/calls per second. Let's go back and have a look at the per-call numbers. Our best case scenario is 0.023ns per call, and our worst case scenario is 0.699ns per call. That means **Direct Call** will cost us 0.23ms per second, and **Indirect Scoped Instantiation** would cost us 6.99ms per second.

If your server is handling 2,000 database saves per second, you are probably running it on more than a MacBook Pro on a single thread. But that is for you to decide. For my use case, I expect the number of users to be much lower and also the number of saves to be much lower.

## Timing Table

Based on my thoughts above, the table below shows each of the method call types at various "calls per second". And let's be honest, if you are in the 100,000/s column, you probably shouldn't be reading this page because you are working on a piece of software that mandates you be much smarter than me.

| Call Type | 250/s | 1,000/s | 10,000/s | 100,000/s |
|--|--|--|--|--|
| Direct Call | 0.006ms | 0.023ms | 0.23ms | 2.3ms |
| Indirect Call | 0.006ms| 0.024ms | 0.24ms | 2.4ms |
|  |  |  |  |  |
| Direct Instantiation Call | 0.009ms | 0.034ms | 0.34ms | 3.4ms |
| Direct Scoped Instantiation Call | 0.008ms | 0.031ms | 0.31ms | 3.1ms |
| Direct Transient Instantiation Call | 0.009ms | 0.037ms | 0.37ms | 3.7ms |
|  |  |  |  |  |
| Indirect Instantiation Call | 0.021ms | 0.086ms | 0.86ms | 8.6ms |
| Indirect Scoped Instantiation Call | 0.174ms | 0.699ms | 6.99ms | 69.9ms |
| Indirect Transient Instantiation Call | 0.167ms | 0.669ms | 6.69ms | 66.9ms |
|  |  |  |  |  |
| Injection Instantiation Call | 0.108ms | 0.431ms | 4.31ms | 43.1ms |
| Injection Scoped Instantiation Call | 0.155ms | 0.619ms | 6.19ms | 61.9ms |
| Injection Transient Instantiation Call | 0.140ms | 0.559ms | 5.59ms | 55.9ms |

## Test Program

```cs
using System;
using System.Runtime.CompilerServices;

using Microsoft.Extensions.DependencyInjection;

namespace SpeedTest
{
    class Program
    {
        static void Main( string[] args )
        {
            RunTests( 100, _ => { }, _ => { } );
            RunTests( 1000000, Console.Write, Console.WriteLine );
        }

        static void RunTests( int count, Action<string> log, Action<string> logLine )
        {
            System.Diagnostics.Stopwatch sw;
            int totalCount = 0;

            var serviceProvider = new ServiceCollection()
                .AddTransient<ITransient, TransientEmptyClass>()
                .AddScoped<IEmpty, EmptyClass>()
                .BuildServiceProvider();

            log( "Testing Direct Call..." );
            totalCount = 0;
            sw = System.Diagnostics.Stopwatch.StartNew();
            for ( int i = 0; i < count; i++ )
            {
                totalCount += GetValue( i );
            }
            sw.Stop();
            logLine( $" Total {sw.ElapsedMilliseconds}ms ({sw.Elapsed.TotalMilliseconds * 1000 / count:0.###}ns per call)" );

            
            log( "Testing Indirect Call..." );
            Func<int, int> fn = GetValue;
            totalCount = 0;
            sw = System.Diagnostics.Stopwatch.StartNew();
            for ( int i = 0; i < count; i++ )
            {
                totalCount += fn( i );
            }
            sw.Stop();
            logLine( $" Total {sw.ElapsedMilliseconds}ms ({sw.Elapsed.TotalMilliseconds * 1000 / count:0.###}ns per call)" );


            logLine( "" );


            log( "Testing Direct Instantiation Call..." );
            totalCount = 0;
            sw = System.Diagnostics.Stopwatch.StartNew();
            for ( int i = 0; i < count; i++ )
            {
                totalCount += new TestClass().GetValue( i );
            }
            sw.Stop();
            logLine( $" Total {sw.ElapsedMilliseconds}ms ({sw.Elapsed.TotalMilliseconds * 1000 / count:0.###}ns per call)" );


            log( "Testing Direct Scoped Instantiation Call..." );
            totalCount = 0;
            var directScopedEmpty = new EmptyClass();
            sw = System.Diagnostics.Stopwatch.StartNew();
            for ( int i = 0; i < count; i++ )
            {
                totalCount += new ScopedTestClass( directScopedEmpty ).GetValue( i );
            }
            sw.Stop();
            logLine( $" Total {sw.ElapsedMilliseconds}ms ({sw.Elapsed.TotalMilliseconds * 1000 / count:0.###}ns per call)" );


            log( "Testing Direct Transient Instantiation Call..." );
            totalCount = 0;
            sw = System.Diagnostics.Stopwatch.StartNew();
            for ( int i = 0; i < count; i++ )
            {
                totalCount += new TransientTestClass( new TransientEmptyClass() ).GetValue( i );
            }
            sw.Stop();
            logLine( $" Total {sw.ElapsedMilliseconds}ms ({sw.Elapsed.TotalMilliseconds * 1000 / count:0.###}ns per call)" );


            logLine( "" );


            log( "Testing Indirect Instantiation Call..." );
            var indirectType = typeof( TestClass );
            totalCount = 0;
            sw = System.Diagnostics.Stopwatch.StartNew();
            for ( int i = 0; i < count; i++ )
            {
                totalCount += ( ( ITest ) Activator.CreateInstance( indirectType ) ).GetValue( i );
            }
            sw.Stop();
            logLine( $" Total {sw.ElapsedMilliseconds}ms ({sw.Elapsed.TotalMilliseconds * 1000 / count:0.###}ns per call)" );


            log( "Testing Indirect Scoped Instantiation Call..." );
            var indirectScopedType = typeof( ScopedTestClass );
            totalCount = 0;
            var indirectScopedEmpty = new EmptyClass();
            sw = System.Diagnostics.Stopwatch.StartNew();
            for ( int i = 0; i < count; i++ )
            {
                totalCount += ( ( ITest ) Activator.CreateInstance( indirectScopedType, indirectScopedEmpty ) ).GetValue( i );
            }
            sw.Stop();
            logLine( $" Total {sw.ElapsedMilliseconds}ms ({sw.Elapsed.TotalMilliseconds * 1000 / count:0.###}ns per call)" );


            log( "Testing Indirect Transient Instantiation Call..." );
            var indirectTransientType = typeof( TransientTestClass );
            totalCount = 0;
            sw = System.Diagnostics.Stopwatch.StartNew();
            for ( int i = 0; i < count; i++ )
            {
                totalCount += ( ( ITest ) Activator.CreateInstance( indirectTransientType, new TransientEmptyClass() ) ).GetValue( i );
            }
            sw.Stop();
            logLine( $" Total {sw.ElapsedMilliseconds}ms ({sw.Elapsed.TotalMilliseconds * 1000 / count:0.###}ns per call)" );


            logLine( "" );


            log( "Testing Injection Instantiation Call..." );
            totalCount = 0;
            var injectionType = typeof( TestClass );
            sw = System.Diagnostics.Stopwatch.StartNew();
            for ( int i = 0; i < count; i++ )
            {
                totalCount += ( ( ITest ) ActivatorUtilities.CreateInstance( serviceProvider, injectionType ) ).GetValue( i );
            }
            sw.Stop();
            logLine( $" Total {sw.ElapsedMilliseconds}ms ({sw.Elapsed.TotalMilliseconds * 1000 / count:0.###}ns per call)" );


            log( "Testing Injection Scoped Instantiation Call..." );
            totalCount = 0;
            var injectionScopedType = typeof( ScopedTestClass );
            using ( var scope = serviceProvider.CreateScope() )
            {
                sw = System.Diagnostics.Stopwatch.StartNew();
                for ( int i = 0; i < count; i++ )
                {
                    totalCount += ( ( ITest ) ActivatorUtilities.CreateInstance( scope.ServiceProvider, injectionScopedType ) ).GetValue( i );
                }
                sw.Stop();
            }
            logLine( $" Total {sw.ElapsedMilliseconds}ms ({sw.Elapsed.TotalMilliseconds * 1000 / count:0.###}ns per call)" );


            log( "Testing Injection Transient Instantiation Call..." );
            totalCount = 0;
            var injectionTransientType = typeof( TransientTestClass );
            sw = System.Diagnostics.Stopwatch.StartNew();
            for ( int i = 0; i < count; i++ )
            {
                totalCount += ( ( ITest ) ActivatorUtilities.CreateInstance( serviceProvider, injectionTransientType ) ).GetValue( i );
            }
            sw.Stop();
            logLine( $" Total {sw.ElapsedMilliseconds}ms ({sw.Elapsed.TotalMilliseconds * 1000 / count:0.###}ns per call)" );
        }

        [MethodImpl( MethodImplOptions.NoInlining )]
        public static int GetValue( int value )
        {
            return ( int ) Math.Pow( value, 5 );
        }
    }

    public interface ITest
    {
        int GetValue( int value );
    }

    public class TestClass : ITest
    {
        [MethodImpl( MethodImplOptions.NoInlining )]
        public TestClass()
        {
        }

        [MethodImpl( MethodImplOptions.NoInlining )]
        public int GetValue( int value )
        {
            return ( int ) Math.Pow( value, 5 );
        }
    }

    public interface IEmpty
    {
    }

    public class EmptyClass : IEmpty
    {
    }

    public class ScopedTestClass : ITest
    {
        [MethodImpl( MethodImplOptions.NoInlining )]
        public ScopedTestClass( IEmpty empty )
        {
        }

        [MethodImpl( MethodImplOptions.NoInlining )]
        public int GetValue( int value )
        {
            return ( int ) Math.Pow( value, 5 );
        }
    }

    public interface ITransient
    {
    }

    public class TransientEmptyClass : ITransient
    {
    }

    public class TransientTestClass : ITest
    {
        [MethodImpl( MethodImplOptions.NoInlining )]
        public TransientTestClass( ITransient empty )
        {
        }

        [MethodImpl( MethodImplOptions.NoInlining )]
        public int GetValue( int value )
        {
            return ( int ) Math.Pow( value, 5 );
        }
    }
}
```
