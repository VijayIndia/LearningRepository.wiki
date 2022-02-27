**Object:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1)Object creation is called as Object Instantiation.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2)Object contains a copy of **variables + Methods**.My understanding that it will contain only variables is wrong.That's the reason we need Data Hiding(Interfaces) to prevent copying the implemented business logics of methods.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3)Object is passed over the internet.Ex: Class Objects are sent directly in the network<br>

**Interfaces:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1)In a good Object Oriented design, object should reveal only interfaces that other objects should interact with.Ex: Every api will be present in the interface and so implementation is hidden from the user.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2)Interfaces **can't contain Variables** because the sole responsibility of interfaces is to provide data hiding.<br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ->As interfaces are accessed by external api/module/layer, we can't have private modifier.so the methods are using public modifiers.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ->For Variables, if they are configured as **Private variables**, then it can't be accessed by external api/module/layer for the above mentioned reason.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ->For Variables, if they are configured as **public variables**, then data hiding will be lost and it be accessed by external api/module/layer which is not a recommended.<br>
so variables shouldn't be used in interfaces.

For the implemented methods.Methods use public access specifier.<br>

|OOPS principle|Explanation|
|---|---|
|Encapsulation|Binding Attributes and Methods into a single entity is called as Encapsulation|
|Data Hiding|Restricting Access to Attributes and Methods.Ex: Private|
|||

