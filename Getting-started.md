
Just start by instantiating a Credentials object.

```java
Credentials credentials = Credentials.builder()
  .host("yourHostName")
  .password("yourPassword")
  .user("yourUsername")
  .schema("yourDatabase")
  .pool("yourPoolName")
  //.port(3306) you can avoid specifying the port (default is 3306)
  .build();
```

## Working Asynchronously

If you are working synchronously, you can skip this section.

### Implementing Executor

In order to work, the AsyncDatabase class needs an implementation of the [Executor](https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/Executor.html) interface.
Internally, each data access operation is a task, implemented via [Runnable](https://docs.oracle.com/javase/7/docs/api/java/lang/Runnable.html) tasks.  
Such tasks are executed by your Executor implementation.

A very simple implementation:

```java
Executor exe = (command) -> new Thread(command).start();
```

If the environment you are working with has strictly rules for async computation, then you may need to use its scheduler.

For example:

```java
Executor exe = YourEnvironmentScheduler::schedule;
```

Here are some examples if you are working with Minecraft plugin-related projects.

Spigot:
```java
Executor exe = (command) -> Bukkit.getScheduler().runTaskAsynchronously(plugin, command);
```

Bungeecord:
```java
Executor exe = (command) -> getProxy().getScheduler().runAsync(plugin, command);
```

Velocity:
```java
Executor exe = (command) -> yourProxyServer.getScheduler().buildTask(plugin, command).schedule();
```

If you are using Sponge, you can get a ready-to-use Executor service called SpongeExecutorService:
```java
SpongeExecutorService exe = Sponge.getScheduler().createAsyncExecutor(plugin);
```

[Read more about task scheduling on Sponge](https://docs.spongepowered.org/stable/en/plugin/scheduler.html#).

### Instantiating AsyncDatabase

Finally, we are ready to use the AsyncDatabase class to access the database. You can get its instance by doing:

```java
AsyncDatabase asyncDb = Mystral.newAsyncDatabase(credentials, exe);
```

The AsyncDatabase class has a lot of methods, which can perform data access operations given callback objects.
Anyway, you don't need to do such complicated things: these methods are heavily overloaded.
Each overload gives different combination of parameters, until we get methods which don't need callback objects, because default callback implementations are already provided internally.

__Remember that every data access method returns a [CompletableFuture](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CompletableFuture.html) object. You must invoke the [whenComplete](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CompletableFuture.html#whenComplete-java.util.function.BiConsumer-) method when accessing the result(s), which could be null.__

## Working synchronously

If you need to work synchronously, just use the Database class.

```java
Database db = Mystral.newDatabase(credentials);
```
This class' usage is almost as similar as its asynchronous counterpart. The main differences are listed in the table below.

<br>
<table>
  <th colspan=3 style="text-align:center">Differences between usages</th>
  <tr>
    <td></td>
    <th><b style="font-size:30px">Sync</b></th>
    <th><b style="font-size:30px">Async</b></th>
  </tr>
  <tr>
    <th>What does it returns?</th>
    <td>The raw result. It could be null.</td>
    <td>A <b>never null</b> CompletableFuture object which <b>wraps</b> the result (it could be null).</td>
  </tr>
  <tr>
    <th>How do I handle exceptions?</th>
    <td>Exceptions in sync usage are unchecked. You don't have to use a try-catch block if it isn't needed.</td>
    <td>You can handle exceptions inside the whenComplete method.</td>
  </tr>
  <tr>
    <th>Who carries out the operations?</th>
    <td>The thread where methods are called from.</td>
    <td>The Executor implementation.</td>
  </tr>
</table>
<br>