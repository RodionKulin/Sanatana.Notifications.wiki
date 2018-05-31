# Dependency Injection
1. Create enum with delivery types that you will use. it's more convenient that remembering integer identifiers. One delivery type is just fine for our example. We will use this enum in DispatchTemplate that will create messages from templates and registering DispatchChannel that will send those messages.
```csharp
public enum DeliveryTypes
{
	Email
}
```

2. Create enum for notification categories. Will be used to match SignalEvents with EventSettings.
```csharp
public enum CategoryTypes
{
        CustomerGreetings,
        BasketReminder,
        PurchaseApprovement
}
```

3. Prepare Autofac container with Sanatana.Notifications components.
Use predefined Autofac modules if you are using Autofac. Or register interfaces yourself in a similar way if using another DI container.

```csharp
var builder = new ContainerBuilder();
builder.RegisterModule(new NotificationsAutofacModule<long>());
```

4. Register EntityFrameworkCore module to use MsSql as database.
```csharp
SqlConnectionSettings connection = new SqlConnectionSettings
{
	Schema = "msg",
	ConnectionString = ConfigurationManager.ConnectionStrings["DefaultConnection"].ConnectionString
};
builder.RegisterModule(new EntityFrameworkCoreAutofacModule(connection));
```

Notice <long> generic parameter that is chosen as long as MsSql is chosen as database. For MongoDb it would be <ObjectId>.

5. Register dispatch templates. Settings will be stored in memory.
```csharp
builder.RegisterModule(new InMemoryEventSettingsAutofacModule<long>(GetEventSettings()));

private List<EventSettings<long>> GetEventSettings()
{
	return new List<EventSettings<long>>()
	{
		new EventSettings<long>()
		{
			ComposerSettingsId = 1,
			CategoryId = (int)CategoryTypes.CustomerGreetings,
			Subscription = new SubscriptionParameters()
			{
				CategoryId = (int)CategoryTypes.CustomerGreetings
			},
			Templates = new List<DispatchTemplate<long>>()
			{
				new EmailDispatchTemplate<long>()
				{
					DeliveryType = (int)DeliveryTypes.Email,
					IsBodyHtml = false,
					SubjectProvider = (StringTemplate)"Test subject to {customer}",
					SubjectTransformer = new ReplaceTransformer(),
					BodyProvider = (StringTemplate)"Hello {customer}",
					BodyTransformer = new ReplaceTransformer(),
				}
			}
		}
	};
}
```

6. Add dispatch channel to serve Email dispatches.
```csharp
builder.RegisterInstance(new DispatchChannel<long>()
{
	Dispatcher = new SmtpEmailDispatcher<long>(new SmtpSettings
	{
		Credentials = new NetworkCredential("mail@mail.ru", "password"),
		EnableSsl = true,
		Server = "smtp.mail.ru",
		Port = 465,
		SenderDisplayName = "Your company name",
		SenderAddress = "mail@mail.ru"
	}),
	DeliveryType = (int)DeliveryTypes.Email
}).AsSelf().SingleInstance();
```

7. Register logger to output exceptions to console.
```csharp
ILogger logger = new ConsoleLogger("DemoLogger", (input, level) => true, true);
builder.RegisterInstance(logger).As<ILogger>().SingleInstance();
```

8. Initialize database tables and table types.
```csharp
IContainer container = builder.Build();
ISenderDbContextFactory contextFactory = container.Resolve<ISenderDbContextFactory>();
contextFactory.InitializeDatabase();
```

9. Resolve Sender and invoke Start to start monitoring incoming events.
```csharp
ISender sender = container.Resolve<ISender>();
sender.Start();
Console.WriteLine("Press enter to stop.");
Console.ReadLine();
sender.Stop(true);
```
