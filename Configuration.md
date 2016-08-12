Each nCubed module contains it owns configuration, this topic covers the general configuration, first add the section:

    <configuration>
        <configSections>
	        <!-- Other sections -->
	        <section**
                    name="nCubed"
                    type="RaraAvis.nCubed.Core.Configurations.N3Section,Optimissa.nCubed.Core"
                    allowLocation="true"
                    allowDefinition="Everywhere"
                    restartOnExternalChanges="true"
                    requirePermission="true" />
        <configSections>
    </configuration>

The general structure for a nCubed configuration contains the next structure:

    <nCubed>
        <!- Common block -->
        <!— Modules -->
    </nCubed>

Now the common block is going to be explained, this would be a complete example:

    <nCubed>
        <System
            activityId="BA175F79-DED1-41DC-8D58-4A41AD6EE045" 
            logId="E1273310-AE0F-41D7-B73F-F07C0D78049E" />
        <Database 
            activityId="F93BBB87-A4B7-436A-8772-A387EE1499D0" 
            sqlCommandTimeOut="10" 
            logSql="True" />
        <Retry>
                <Process 
                    retryName="Process" 
                    retryCount="1" 
                    firstFastRetry="False" 
                    retryInterval="1000" />
                <Database 
                    retryName="Database" 
                    retryCount="1" 
                    firstFastRetry="False" 
                    initialRetry="100" 
                    incrementalRetry="150" />
                <Messaging 
                    retryName="Messaging" 
                    retryCount="1" 
                    firstFastRetry="False" 
                    minBackOff="100" 
                    maxBackOff="200" 
                    deltaBackOff="100" />
            </Retry>
        </System>
        <!-- nCubed specific sections -->
    </nCubed>

###System element###
Contains the system general information, it contains several sections that are used along all the system.

_activityId_ is a GUID identifying this section and is used for logging, (explained below).  
_logId_ log id that is going to be stored, it will be used later for third party tools.

###Database element###
Contains the configuration referred to database access.

_activityId_ is a guid that identifies this section.  
_sqlCommandTimeOut_ number seconds before timeout.  
_logSQL_ if it’s *true* it registers all querys launched to database, *false* otherwise.  

###Retry element###
Configures the retry processing, nCubed allow several retrying types, all the elements share the next attributes, time measure is millisecond.

_retryName_ name for this retry, *default DefaultRetry*.  
_retryCount_ retrying times, *default 3*.  
_firstFastRetry_ *true* if the first attempt is going to be executed immediately, if *false* it will be attempted in the specified period of time.

####Process Element####
Used for any process that the system needs to use and would be susceptible to faults (third party libraries, long time processes…).  

_retryInterval_ retry interval, *default* 2.0, a sequence example: 2, 2, 2,…

#####Database element#####
Retrying over database, custom attributes are:

_initialRetry_ first retry interval, *default 2.0*.  
_incrementalRetry_ increment interval to apply for, *default 1.0*, example: 2,4,6,8,…  

#####Messaging element#####
Several nCubed componentes use messaging, this section is used for configuring those retries, in that way the back-off algorithm is used, it main property is the back-off algorithm whose main purpouse is allow repeated transmissions using these attributes.  

_minBackOff_ minimum backOff *default 1000.0*  
_maxBackOff_ maximum backOff *default 3000.0*  
_deltaBackOff_ backOff incremente *default 500.0*  
