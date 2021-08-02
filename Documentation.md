## Functional Methods

```lua
-- Creates a new parallax effect object and takes in an optional default speed to be applied to all layers.
function parallaxEffect.new(speed: number?)
```

```lua
-- Pushes the layers into the direction of the delta (negative is left and positive is right)
-- and the distance they go is affected by the speed, the layer position, and this delta.
function parallaxEffect:Update(deltaValue: number)
```

```lua
-- Inserts a new layer into the effect and will dynamically update the rest if it affects them.
function parallaxEffect:AddLayer(layerContentId: string, overrideSpeed: number?, optionalIndex: number?)
```

```lua
-- Mounts the layers onto a GUI, thus rendering them.
function parallaxEffect:Mount(mount: GuiBase2d)
```

```lua
-- Destroys the layers in the parallax without destroying the object itself.
function parallaxEffect:ClearLayers()
```

```lua
-- Clones the given parallax effect and gives you the copy.
function parallaxEffect:Clone()
```

```lua
-- Destroys the parallax and clears the layers, this can be hooked up with a maid.
function parallaxEffect:Destroy()
```

```lua
-- Allows you to dynamically change the speed applied to effect. (manually set speeds won't be overridden by this)
function parallaxEffect:SetSpeed(speed: number)
```

## Utility Methods

```lua
function parallaxEffect:GetLayers() : {[number]: layerInformation}
function parallaxEffect:GetMount() : GuiBase2d?
function parallaxEffect:GetSpeed() : number
function parallaxEffect:IsMounted() : boolean