# EventSettings
## Required properties
-EventSettingsId - Required unique identifier. Assigned by database if database storage is chosen. By default should be assigned manually cause settings are stored in memory.

-CategoryId - Identifier used to match incoming SignalEvent to EventSettings. SignalEvents can come from IDirectSignalProvider, WcfSignalProvider or other SignalProviders including custom.

-Subscription - Query settings describing how to select subscribers that will be notified.

-[Templates](https://github.com/RodionKulin/Sanatana.Notifications/wiki/Configuration---DispatchTemplates) - Builders that hold required configuration to construct SignalDispatch that will be send.


## Optional properties
-DisplayName - Optional field for display in UI.

-CompositionHandlerId - Optional identifier to match EventSettings with custom ICompositionHandler. Default ICompositionHandler is used if value if left null. If you need to override selecting subscribers, building dispatches, scheduling and updates you can do it via appropriate database queries interfaces or by overriding whole ICompositionHandler that is doing the pipelining.

-Updates - Query settings to update data for subscribers after receiving a SignalEvent. Update data like incrementing a number of messages sent and latest send time.



# EventSettings.Subscription
Subscription describes how to perform joined select for subscribers. It specifies which tables to query and what properties to check. It is 3 subscription tables that get joined on select:<br/>
SubscriberDeliveryTypeSettings;<br/>
SubscriberCategorySettings;<br/>
SubscriberTopicSettings.<br/>

## Example 1 - DeliveryType only
It is required to notify every user that has email address specified and email delivery enabled.

Set SubscriptionParameters properties:
```csharp
Subscription = new SubscriptionParameters()
{
      DeliveryType = (int)DeliveryType.Email,
      CheckDeliveryTypeEnabled = true
}
```
Requires:<br/>
Create SubscriberDeliveryTypeSettings for each user with address used to notify.


## Example 2 - Topic
It is required to notify all users subscribed to comments under blog post and be able to unsubscribe from each post individually.

Set SubscriptionParameters properties:<br/>
```csharp
Subscription = new SubscriptionParameters()
{
     CheckTopicEnabled = true,
     CategoryId = (int)Category.Comments
}
```

You will also need to specify TopicId when calling one of SignalProvider methods:<br/>
```csharp
RaiseEventAndMatchSubscribers(..., topicId=postId);
RaiseEventForSubscribersDirectly(..., topicId=postId);
```

Requires:<br/>
Create SubscriberDeliveryTypeSettings for each user with address used to notify.<br/>
Create SubscriberTopicSettings for each post that user is subscribed to.


## Example 3 - Category and Topic
It is required to introduce a toggle button for each user to switch on and off all notifications about post comments but still send other notifications to them anyway.

Set SubscriptionParameters properties:<br/>
```csharp
Subscription = new SubscriptionParameters()
{
     CategoryId = (int)Category.Comments,
     CheckCategoryEnabled = true
}
```

You will also need to specify TopicId when calling one of SignalProvider methods:
```csharp
RaiseEventAndMatchSubscribers(..., topicId=postId);
RaiseEventForSubscribersDirectly(..., topicId=postId);
```

Requires:<br/>
Create SubscriberDeliveryTypeSettings for each user with address used to notify.<br/>
Create SubscriberCategorySettings for each user in each category. <br/>
Create SubscriberTopicSettings for each post that user is subscribed to.