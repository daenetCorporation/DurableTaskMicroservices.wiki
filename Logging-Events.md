- ServiceHost: 1-99
- OrchestrationBase 100-199
- TaskBase 200-299

````csharp
public static class EventIds
    {
        public static class ServiceHost
        {
            private const int Base = 1;

            /// <summary>
            /// Logged when <see cref="ServiceHost.StartServiceHostAsync"/> is called.
            /// </summary>
            public const int ServiceStarted = Base;

            /// <summary>
            /// Logged in <see cref="ServiceHost.StartServiceHostAsync"/> after config.xml files 
            /// were successfuly loaded.
            /// </summary>
            public const int ConfigLoaded = Base + 1;

            /// <summary>
            /// Logged in <see cref="ServiceHost.StartServiceHostAsync"/> every time a 
            /// new MicroService gets started.
            /// </summary>
            public const int InstanceCreated = Base + 2;

            /// <summary>
            /// Logged in <see cref="ServiceHost.StartServiceHostAsync"/> every time a MicroService fails to start.
            /// </summary>
            public const int InstanceCreationFailed = Base + 3;

            /// <summary>
            /// Logged in <see cref="ServiceHost.StartServiceHostAsync"/> after all MicroServices were started and the TaskHubWorker is ready.
            /// </summary>
            public const int HostCreated = Base + 4;

            /// <summary>
            /// Logged in <see cref="ServiceHost.StartServiceHostAsync"/> if no config.xml file was found.
            /// </summary>
            public const int NoConfigFilesFound = Base + 5;

            /// <summary>
            /// Logged in <see cref="ServiceHost.StartServiceHostAsync"/> if something unexpected happens.
            /// </summary>
            public const int HostFailed = Base + 6;

            /// <summary>
            /// Logged in <see cref="ServiceHost.loadKnownTypes"/> if loading of an Assembly failed.
            /// If the Assembly isn't needed, this log message is not critical.
            /// Some Assemblies like System.Net are not loadable.
            /// </summary>
            public const int AssemblyLoadingFailed = Base + 7;
        }

        public static class OrchestrationBase
        {
            private const int Base = 100;

            public const int OrchestrationStarted = Base;
            public const int OrchestrationEnded = Base + 2;
            public const int OrchestrationFailed = Base + 3;
        }

        public static class TaskBase
        {
            private const int Base = 200;

            public const int TaskStarted = Base;
            public const int TaskEnded = Base + 2;
            public const int TaskFailed = Base + 3;
        }
    }
````
