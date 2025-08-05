GraphLink is an UnrealEngine plugin that can be downloaded from [Fab](https://www.fab.com/listings/140cd78b-10c2-469a-9934-e538aa433ef9)

> GraphLink allows you to quickly create visual links inside Blueprints to C++ code, Blueprints (and BP nodes), assets, or external websites. Streamline navigation and improve project organization.

<img src="https://github.com/user-attachments/assets/2c0886ed-1543-4bde-91bd-e452ca018ae8" width="600"/>

## New in Version 2

We now support visualizing any website directly in the graph!

<img width="600" height="350" alt="NodeWebsite" src="https://github.com/user-attachments/assets/ddc25e3b-9991-4883-a7d4-212db9626258" />

## Link Modes
The plugin allows for 3 link modes: Asset/Blueprint Link, C++(UHT) Symbols link or Hyperlink.

Here are some examples based on the linking setup:

<img src="https://github.com/user-attachments/assets/e607bb1b-ddcb-415b-9a51-f873c13b28ae" width="200"/>
<img src="https://github.com/user-attachments/assets/2eeab9db-589d-4004-a9dc-10a8f22ef738" width="200"/>
<img src="https://github.com/user-attachments/assets/1e5987be-5b5b-4464-8252-4c1f8f7ece41" width="200"/>
<img src="https://github.com/user-attachments/assets/c98010aa-eea9-46f1-95e0-ed8529e37cc8" width="200"/>
<img src="https://github.com/user-attachments/assets/9587aff5-debc-4a6f-a123-d034a5d71e7e" width="200"/>
<img src="https://github.com/user-attachments/assets/164190fe-6a7d-44d3-9ff2-e5130d94fa9b" width="200"/>
<img src="https://github.com/user-attachments/assets/0275d054-2033-449d-905d-a1776f1f78d8" width="200"/>

All of them can be double-clicked and would jump you into their target.


## How to set up a GraphLink node

Setting up a GraphLink node is as easy as creating it from the BP nodes wizard and customizing it on its details panel:

<img src="https://github.com/user-attachments/assets/a8532d97-dcbb-476e-9f5f-c6e974607a71" width="600"/>

## How to set up a Captured View
When targeting Blueprints, we can define a target to any node in any blueprint. It would also store the current view on that Blueprint (zoom and exact graph view position).

To set it up position your view in the target Blueprint and select the target node. Once done, press the GraphLink toolbar button.

<img src="https://github.com/user-attachments/assets/2e915b09-39b0-4010-ae5c-893841858c89" width="600"/>

Once a captured view is stored, creating a GraphLink will automatically set it up with it as target.

Alternatively, go into any GraphLink node and click on "MakeFromGraphLink" button

<img src="https://github.com/user-attachments/assets/b52b9604-edc9-4f32-b76e-f1ced2c033e7" width="400"/>

