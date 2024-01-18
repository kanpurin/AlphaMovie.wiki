```mermaid
classDiagram
    あ <|-- a
    あ <|-- Fish
    あ <|-- Zebra
    あ : +int age
    あ: gender
    あ: +isMammal()
    あ: +mate()
    class a{
      +String beakColor
      +swim()
      +quack()
    }
    class Fish{
      -int sizeInFeet
      -canEat()
    }
    class Zebra{
      +bool is_wild
      +run()
    }
```

[
![AlphaMovie](https://github.com/kanpurin/AlphaMovie/assets/56508025/0db76c32-98dc-4bcb-86bc-48a0dc13c456)
](https://lucid.app/lucidchart/5b19eca1-208f-4d7a-b702-b47b59440fc7/edit?beaconFlowId=FC0C7574C87BC73B&invitationId=inv_cffafd11-0124-4bbe-b135-b32e2d68d559&page=HWEp-vi-RSFO#)
