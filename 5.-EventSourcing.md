###Configuration###

This is an example showing where are the differents assemblies required for the Application.

    <nCubed>
        <ES activityId="C300BEE7-55D3-4B83-AAE6-93A0D63866E4">
            <typesConfiguration>
                <serializeTypes>
                    <events>
                        <types>
                            <type key="TST" file="RaraAvis.nCubed.EventSourcing.Test.dll" />
                            <type key="BUS" file="RaraAvis.nCubed.EventSourcing.Infrastructure.dll" />
                            <type key="EDT" file="RaraAvis.nCubed.EventSourcing.Core.dll" />
                            <type key="SER" file="RaraAvis.nCubed.Core.dll" />
                            <type key="MNG" file="RaraAvis.nCubed.Core.Messaging.dll" />
                            <type key="INF" file="RaraAvis.nCubed.Core.Infrastructure.dll" />
                        </types>
                    </events>
                </serializeTypes>
                <bus>
                     <types>
                         <type key="TST" file="RaraAvis.nCubed.EventSourcing.Test.dll" />
                         <type key="BUS" file="RaraAvis.nCubed.EventSourcing.Infrastructure.dll" />
                         <type key="EDT" file="RaraAvis.nCubed.EventSourcing.Core.dll" />
                         <type key="SER" file="RaraAvis.nCubed.Core.dll" />
                         <type key="MNG" file="RaraAvis.nCubed.Core.Messaging.dll" />
                         <type key="INF" file="RaraAvis.nCubed.Core.Infrastructure.dll" />          
                     </types>
                </bus>
                <eventHandlers>
                     <types>
                         <type key="Test" path="" file="RaraAvis.nCubed.EventSourcing.Test.dll" />
                     </types>
                </eventHandlers>
            </typesConfiguration>
        </ES>
    </nCubed>

###BootStrap###

There are severa objects useful, for example EventBus object that raises events or FakeEventSourcedRepository for store events in database, both of them can be instantiated as for example:

    public static IBus<EventDispatcher, IEventHandler> EventBus
    {
        get
        {
            return SystemFactory<EventSourcingContainer<JsonTextSerializer>>.Container.EventBus;
        }
    }

    public IEventSourcedRepository EventSourcedRepository
    {
        get
        {
            return SystemFactory<EventSourcingContainer<JsonTextSerializer>>.Container.CreateEventSourced();
        }
    }

In this case we are using JsonTextSerializer, but a Xml serializer is also available.

The events must be created using IEvent interface if you want only to raise events, in case of you prefer use EventSourcing a versioned event you must use is IVersionedEvent interface.

The entity that handles this events must implement IEventSourced interface, in aim of simplicity you can use a EventSourced object that is already defined, as for example.

    public class FakeVersionedEntity : IEventSourced
    {
        private EventSourced EventSourced { get; set; }
        public string FakeString { get; set; }

        public Guid Id
        {
            get
            {
                return EventSourced.Id;
            }
        }

        public int Version
        {
            get
            {
                return EventSourced.Version;
            }
        }

        public Queue<IVersionedEvent> Events
        {
            get
            {
                return EventSourced.Events;
            }
        }

        public FakeVersionedEntity(Guid id)
        {
            this.EventSourced = new EventSourced(id);
            this.EventSourced.Handles<FakeEvent>(OnFakeEvent);
        }

        public FakeVersionedEntity() : this(Guid.NewGuid())
        {
            
        }

        public void RaiseFakeEvent(FakeEvent @event)
        {
            this.EventSourced.Update(@event);
        }

        private void OnFakeEvent(FakeEvent @event)
        {
            this.FakeString += @event.TestString;
        }

        public void ApplyEvents(IEnumerable<IVersionedEvent> events)
        {
            EventSourced.ApplyEvents(events);
        }
    }

Normally you call a public method (RaiseFakeEvent) and the EventSourced handles this, you must specify the method that handles it in the constructor.

If you want to save this events you can call EventSourcedRepository (as we described above) and call Save() method that will store the events and publish them.

You can also publish events using PublishX() methods from EventBus object.

If you need to restore an object from database you can get the events and use ApplyEvents() method that will update object to the previous state.