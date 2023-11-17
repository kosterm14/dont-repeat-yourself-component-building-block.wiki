Ik heb van de home page van mijn website voor de opdrachtgever een component gemaakt. Dit heb ik gedaan in Svelte.

## Aanmaken

Ik begon door een lege component aan te maken. Dit deed ik door een library mapje (lib) aan te maken. Dit wordt de component library. In dit mapje maakte ik een components map. Ik heb hierin een header component, een footer component en een homepage component.

![image](https://github.com/kosterm14/dont-repeat-yourself-component-building-block/assets/61830362/572c0dfd-a665-4b78-98d8-da63a66f73c9)

## Import

Ik importeerde daarna de library om zo mijn component op te halen op de juiste pagina. Dit deed ik door de juiste route in mijn script te zetten.

``` js
<script>
    import Homepage from "../lib/components/homepage.svelte";
</script>
```

Hierna kon ik het component inladen door

```<Homepage />```

te schrijven hieronder.

Dit zorgt ervoor dat alle code die in mijn homepage component zit ingeladen wordt op deze plek.

<img src= "https://github.com/kosterm14/dont-repeat-yourself-component-building-block/assets/61830362/479f0fd7-c9e8-41a2-b9b2-25bc83a67c3d" width= 20%>



