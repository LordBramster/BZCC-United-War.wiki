<!-- HEADER IMAGE -->
<p align="center">
  <img width="100%" src="https://raw.githubusercontent.com/LordBramster/BZCC-United-War/refs/heads/main/Extras/Images/United_War_Stripes_Title_Info.png">
</p>
<!-- HEADER IMAGE -->

# Objects 🌴
Assets (models, ODFs, and more) follow these naming conventions:

## Units

`<Faction-Letter><Class-Letter><Name>##_<Variant-Letter>`

### Category
```
v - Vehicle
b - Building
p - Powerup
s - Soldier (Pilot/Soldier)
```
### Variants
```
*s - Flier (Space)
*a - Flier (Air)
*u - Underground
*w - Watercraft

*_x - Empty / No Pilot
*_e - Experimental
*_z - Prop / Sleep
*_v - Upgraded?
*_m - Mission-specific
```
### Examples
```
uvmlay.odf (Minelayer)
uvsrocket.odf (Pilotable Rocket)
ubcomm.odf (Comm Tower)
upmits.odf (MITS Mine Powerup)
uvtank00x.odf (Empty Tank)
uvscarr00z.odf (Prop Flier Carrier)
```

## Props

`p<Class-Letter><Category-Letter><Name>##`

```
pa - artifact
pb - building
pc - creature
pd - deposit/pool
po - object
pf - foliage
pr - rock
ps - scrap/resource
```

### Category

```
c - colony
d - desert
```

(Optional)
```
f - Scion
i - UAN/ISDF
u - UDF
r - RDSA
```

### Examples
```
prdrock00.odf (Desert Rock)
pbcrefin00.odf (Colony Refinery)
psxcrys00.odf (Excavated Crystal Scrap)
```

## FX

`fx<Category><Name>`

### Examples

```
fxshields
fxdust
```