## Choose DispatchTemplate according to delivery type
Each type of SignalDispatch is constructed by a separate DispatchTemplate:<br/>

| Template      | Dispatch      | Dispatcher |
| ------------- | ------------- | ------------ |
| EmailDispatchTemplate  | EmailDispatch  | SmtpEmailDispatcher  |
| HttpDispatchTemplate  | HttpDispatch  | HttpDispatcher  |
| StoredNotificationTemplate  | StoredNotificationDispatch  | StoredNotificationDispatcher  |

Your custom SignalDispatch type will require custom DispatchTemplate that will implement Build method.

## Template properties
-DispatchTemplateId - Identifier. Only required if stored in database. Is set by database itself.

-EventSettingsId - Foreign key to join with EventSettings. Only required if stored in database. Is set in database queries layer.

-DisplayName - Optional field for display in UI.

-DeliveryType - Delivery type identifier to assign to SignalDispatch. Will be used to match constructed SignalDispatch with DispatchChannel.

-ScheduleSet - Optional identifier. If not null enables scheduling of dispatches for later sending. ScheduleSet is used to match SubscriberScheduleSettings set of daytime intervals that user chosen to receive notifications.

-IsActive - Toggle to enable or disable building SignalDispatches from this Template. Often used in conjunction with storing EventSettings and DispatchTemplates in database.

Other properties are specific to each type of delivery.
For example EmailDispatchTemplate has:<br/>
-SubjectProvider - provider of template string used to construct email subject. Can be StringTemplate, ResourceTemplate, FileTemplate or custom ITemplateProvider.<br/>

-SubjectTransformer - method used to combine template string with SignalEvent data. Can be ReplaceTransformer, LimitedLengthReplaceTransformer, XsltTransformer or custom ITemplateTransformer.


## Multiple DispatchTemplates in single EventSettings
In case of multiple Templates associated with EventSettings subscriber will receive multiple dispatches. For example Email template can be specified alongside SMS template in a single EventSettings to use both.


## Multiple EventSettings matching same CategoryId
SignalEvent is matched to EventSettings by CategoryId integer. It is allowed to configure multiple EventSettings with same category. This can be required to notify different sets of subscribers about same event. 

For example, on new post added to CMS in cats category we may want to notify all subscribers to new posts about cats and also notify moderators about new post added with a different text. To notify those two sets of subscribers we can define 2 EventSettings with same categoryId value, but different EventSettings.Subscription.
