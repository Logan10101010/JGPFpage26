# Header

lsdjfg;lishadjgp;oiasudp9[8wetay;olasidjg;olausdfgpoasdjv;lfasdj

## header 2


sdjfhlsdkjhl

```javascript
window.initFunction = async function () {
    var asyncEngineCreation = async function () {
        try {
            return createDefaultEngine();
        } catch (e) {
            console.log("the available createEngine function failed. Creating the default engine instead");
            return createDefaultEngine();
        }
    };

    window.engine = await asyncEngineCreation();
    if (!engine) throw "engine should not be null.";
    startRenderLoop(engine, canvas);
    window.scene = createScene();
};
``

There you go!

<img src="assets./test.png" alt="alternatetext">