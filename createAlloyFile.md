```mermaid
flowchart TD
s((Start)) --> A{{file !exist and !isReadable?}} 
A -- yes --> B(Error)
B --> C(Return False)
C --> D((End))
A -- no --> E{{loadOBMandCreateAlloy?}}
E -- yes --> F(ToAlloy.createAlloyFile)
F --> G(Print)
G --> H(Return True)
H --> I((End))
E -- no --> J(Error!)
J --> K(Return False)
K --> L((End))

```
