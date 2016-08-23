This is the wiki page related to DDD module.

###Configuration###

One complete DDD example could be this, this section goes under <System> element as explained before.

    <nCubed>
        <DDD activityId="9F36F387-D738-4DAB-BFF9-3D1445C03435">
            <typesConfiguration>
                <applicationServices>
                    <types>
                        <type 
                            key="AcmeApplication"                      
                            path="folder_to_assemblies"  
                            file="assembly_name" />
                    </types>
                </applicationServices>
                <domainServices>
                    <types>
                        <type 
                            key="AcmeDomain"                    
                            path="folder_to_assemblies" 
                            file="assembly_name" />
                    </types>
                </domainServices>
                <repositories>
                    <types>
                        <type 
                            key="AcmeRepositories" 
                            path="folder_to_assembly" 
                            file="assemly_name" />
                    </types>
                </repositories>
            </typesConfiguration>
        </DDD>
  </nCubed>

###DDD log###

+ Name: RaraAvis-N3-DDD-Error
+ ActivityId: _logid_ attribute 

###Configuration parts###
 *`<typesConfiguration>`* This section will include all libraries with all required types.

Inside this there are several elements for each one of the DDD layers *`<applicationServices>`* *`<domainServices>`* *`<repositories>`*.

All of them include  a *`<types>`* element that stores one or more *`<type>`* elements, one *`<type>`* element contains this:

+ _key_: unique name identifying this type group, it can not be repeteaded.
+ _path_: Folder that stores all assemblies, by default is the application folder, in case of webservices it does not include the _/bin/_ part so it's necessary to add the complete path.
+ _file_: assembly filename.

###Environment creation###

####Folder creation####

You need to create as many projects as layers, multiply by services (or microservices).

+ _Presentation layer_: It can be a web services, WPF application, Windows forms.
+ _Application layer_: Pumbling layer, sometimes splitted in Dto layer and application layer.
+ _Domain layer_: The main one, this folder contains the next subfolders (where X is the project name).

A possible folde structure for domain layer:

+ ModuleX
  + ServicesX    
    _Domain services_
  + AggregatesX   
    _Each aggregate has the next structure_
    + RepositoryX     
      _Repository interfaces_
    + Enums
  + ValueObjects
  + Constants

A possible folde structure for infrastructure layer dataSource oriented (not only databases).

+ Mapping    
  _If you are using some kind of mapping, it will be here._
+ Migrations   
  _For CodeFirst migrations (if you are using them)_.
+ Repositories    
  _Repositories interfaces implementation_.

####Logic container creation####
Like a kind of bootstrapper creates and initializes all the application objects, so due to this normally is useful create it in a common place like Application layer.

Normally it will be only necessary create a kind of shortcut methods for create objects.

    public static class AcmeContainer
    {
        public static T GetObject<T>() where T : class
        {
            return SystemFactory<DDDContainer>.Container.Constructor.CreateObject<T>();
        }
        public static T GetRequiredObject<T>() where T : class
        {
            return SystemFactory<DDDContainer>.Container.Constructor.CreateRequiredObject<T>();
        }
        public static T GetApplication<T>() where T : class, IDisposable 
        {
            return SystemFactory<DDDContainer>.Container.Constructor.CreateWideFactory<T>().Factory.Value;
        }
    }

These are the most common methods, `_GetObject<T>_` returns a object from container the difference with `_GetRequiredObject<T>_` is the last one will raise an error if object can not be created.

`_GetApplication<T>_` also returns an object but in this case is a complex object, the difference is in this case there is a object hierarchy in wich the last one is the same for all but the rest are different objects, it's very useful for database access where only one database connection must exist apart from the rest of the objects.
