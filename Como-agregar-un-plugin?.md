* Crea un nuevo proyecto
* Agrega PluginManagement y Model como bibliotecas
* Crea una clase que implemente la interfaz Plugin
* Registra el nombre completo de la clase en el archivo de plugins.xml. Por ejemplo, si creaste un plugin DummyPlugin en el paquete inception.plugin.dummy, el archivo plugins.xml debe quedar como:
```xml
<plugins>
    ...
    <plugin>inception.plugin.dummy</plugin>
    ...
</plugins>
```
* Agrega el plugin como biblioteca de Inception.