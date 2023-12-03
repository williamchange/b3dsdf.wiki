# Nodegroup Previews

**Note** This page is work in progress(incomplete).

All of the following examples uses the object coordinates as the input vector (Texture Coordinates > Object) on a plane, with the exception of 3D primitives which were raymarched using UV sphere as a container.

[2D](#2d-sdf-primitives) /
[2D L-inf](#2d-sdf-primitives-l-infmax-norm) /
[3D](#3d-sdf-primitives) /
[Patterns](#sdf-patterns) /
[SDF Ops](#sdf-operators) /
[UV Ops](#uv-operators) /
[Vector Ops](#vector-operators) /
[Tiling](#tiling) /
[Misc](#misc)

[2D SDF Primitives](#2d-sdf-primitives)
- [sdArc](#sdarc)
- [sdArrow](#sdarrow)
- [sdBezier](#sdbezier)
- [sdBlobbyCross](#sdblobbycross)
- [sdBox](#sdbox)
- [sdBoxOriented](#sdboxoriented)
- [sdCircle](#sdcircle)
- [sdCosine](#sdcosine)
- [sdCross](#sdcross)
- [sdCutDisk](#sdcutdisk)
- [sdCircleWave](#sdcirclewave)
- [sdDogBone](#sddogbone)
- [sdEgg](#sdegg)
- [sdEllipse](#sdellipse)
- [sdEllipseN](#sdellipsen)
- [sdFlatJoint](#sdflatjoint)
- [sdRoundJoint](#sdroundjoint)
- [sdHeart](#sdheart)
- [sdHexagon](#sdhexagon)
- [sdHexagram](#sdhexagram)
- [sdHorseshoe](#sdhorseshoe)
- [sdHyperbolicCross](#sdhyperboliccross)
- [sdMoon](#sdmoon)
- [sdNgon](#sdngon)
- [sdOctogon](#sdoctogon)
- [sdOneOverX](#sdoneoverx)
- [sdParabola](#sdparabola)
- [sdParabolaSegment](#sdparabolasegment)
- [sdParallelogram](#sdparallelogram)
- [sdPentagon](#sdpentagon)
- [sdPie](#sdpie)
- [sdQuad](#sdquad)
- [sdQuadraticCircle](#sdquadraticcircle)
- [sdRhombus](#sdrhombus)
- [sdRoundedBox](#sdroundedbox)
- [sdRoundedX](#sdroundedx)
- [sdRoundedCross](#sdroundedcross)
- [sdRing](#sdring)
- [sdSegment](#sdsegment)
- [sdSpiral](#sdspiral)
- [sdSpiralArcs](#sdspiralarcs)
- [sdSpiralARound](#sdspiralaround)
- [sdSpiralASquare](#sdspiralasquare)
- [sdStar](#sdstar)
- [sdStar5](#sdstar5)
- [sdSquircle](#sdsquircle)
- [sdSquircleCheap](#sdsquirclecheap)
- [sdTrapezoid](#sdtrapezoid)
- [sdTrapezoidY](#sdtrapezoidy)
- [sdTunnel](#sdtunnel)
- [sdVesica](#sdvesica)
- [sdVesicaSegment](#sdvesicasegment)
- [sdSquareStairs](#sdsquarestairs)
- [sdStairs](#sdstairs)
- [sdUnevenCapsule](#sdunevencapsule)
- [sdUnevenCapsuleY](#sdunevencapsuley)

[2D SDF (L-inf/Max Norm)](#2d-sdfln-primitives)
- [sdBoxLN](#sdboxln)
- [sdCircleLN](#sdcircleln)
- [sdEllipseLN](#sdellipseln)
- [sdParabolaLN](#sdparabolaln)
- [sdParabolaSegmentLN](#sdparabolasegmentln)
- [sdLineLN](#sdlineln)
- [sdRoundBoxLN](#sdroundboxln)
- [sdRhombusLN](#sdrhombusln)

[SDF Triangle](#sdf-triangle)
- [sdTriangle](#sdtriangle)
- [sdTriangleIsoceles](#sdtriangleisoceles)
- [sdTriangleEequilateral](#sdtriangleequilateral)

[SDF Polygon](#sdf-polygon)
- [sdPolygon4](#sdpolygon4)
- [sdPolygon8](#sdpolygon8)

[Patterns](#patterns)
- [sdRunes](#sdRunes)
- [sdTruchet](#sdTruchet)

[3D SDF Primitives](#3d-sdf-primitives)
- [sdBezier](#sdbezier3d)
- [sdBox](#sdbox3d)
- [sdBoxFrame](#sdboxframe)
- [sdCone](#sdcone)
- [sdCappedTorus](#sdcappedtorus)
- [sdCappedCone](#sdcappedcone)
- [sdCutHollowSphere](#sdcuthollowsphere)
- [sdCutSphere](#sdcutsphere)
- [sdDeathStar](#sddeathstar)
- [sdEllipsoid](#sdellipsoid)
- [sdHexPrism](#sdhexprism)
- [sdLink](#sdlink)
- [sdOctahedron](#sdoctahedron)
- [sdRoundedCylinder](#sdroundecylinder)
- [sdRoundCone](#sdRoundCone)
- [sdRhombus3D](#sdrhombus3d)
- [sdSegment](#sdsegment3D)
- [sdSphere](#sdsphere)
- [sdSolidAngle](#sdsolidangle)
- [sdTorus](#sdtorus)
- [sdTriangle](#sdtriangle3d)
- [sdTriPrismBound](#sdtriprismbound)
- [sdTriPrism](#sdtriprism)
- [sdVerticalSegment](#sdverticalsegment)
- [sdVerticalCappedCone](#sdverticalcappedcone)
- [sdVerticalRoundCone](#sdverticalroundcone)

[SDF Operators](#sdf-operators)
- [opOnion](#oponion)
- [opDilate](#opdilate)
- [opHermitePulse](#ophermitepulse)
- [opDivide](#opdivide)
- [opPipe](#oppipe)
- [opExclusionXOR](#opexclusionxor)
- [opEngrave](#opengrave)
- [opGroove](#opgroove)
- [opTongue](#optongue)
- [opUnion](#opunion)
- [opXor](#opxor)

[UV Operators](#uv-operators)
- [opUVGrid](#opuvgrid)
- [opUVRandomRotate](#opuvrandomrotate)
- [opUVRandomFlip](#opuvrandomflip)

[Vector Operators](#vector-operators)
- [opPolar](#oppolar)
- [opBend](#opBend)
- [opElongate](#opElongate)

[Tiling](#tiling)
- [opHexagonGrid](#ophexagongrid)

[Misc](#misc)
- [sdViewer](#sdviewer)

# 2D SDF Primitives

## sdArc
[⬆️](#nodegroup-previews)

![arc](https://user-images.githubusercontent.com/830253/163706905-feda403f-4839-4c23-824c-3ae64fd6031f.jpg)

## sdArrow
[⬆️](#nodegroup-previews)

![arrow](https://user-images.githubusercontent.com/830253/165599885-c144a3c0-2787-4227-989c-a312e38642fe.png)

## sdBezier
[⬆️](#nodegroup-previews)

![bezier](https://user-images.githubusercontent.com/830253/163706870-58d974a9-5e73-4557-b75b-2abb8139c227.jpg)

## sdBlobbyCross
[⬆️](#nodegroup-previews)

![sdblobbycross](https://user-images.githubusercontent.com/830253/163738923-b84d01a5-90d7-45f3-9b0d-66cb6c1fae2d.jpg)

## sdBox
[⬆️](#nodegroup-previews)

![box](https://user-images.githubusercontent.com/830253/163707003-5cb33b1a-22f9-4344-892a-69dd0e1d9ab0.jpg)

## sdBoxOriented
[⬆️](#nodegroup-previews)

![boxoriented](https://user-images.githubusercontent.com/830253/170239054-e9939d09-6409-446d-9051-0c6973371d18.png)

## sdCircle
[⬆️](#nodegroup-previews)
This is the same as subtracting a constant from the vector length node

![circle](https://user-images.githubusercontent.com/830253/163707205-1e1238b4-a15f-48b5-921b-eb6ad0662c0d.jpg)

## sdCosine
[⬆️](#nodegroup-previews)

![cosine](https://user-images.githubusercontent.com/830253/165988800-4995ded1-0a96-4d48-b6e4-fb0eda2d2c5b.png)

## sdCross
[⬆️](#nodegroup-previews)

![cross](https://user-images.githubusercontent.com/830253/163707585-48255e7c-d4e7-40df-8995-cb40ea7a1f86.jpg)

## sdCutDisk
[⬆️](#nodegroup-previews)

![cutdisk](https://user-images.githubusercontent.com/830253/163707696-a006e854-6f48-4268-aab7-d24553c53bb2.jpg)

## sdCircleWave
[⬆️](#nodegroup-previews)

![circlewave](https://user-images.githubusercontent.com/830253/193732927-1f23a975-55e5-433e-ab57-85c6656fc8bd.png)

## sdDogBone
[⬆️](#nodegroup-previews)

![sdDogBone](https://github.com/williamchange/b3dsdf/assets/830253/f66140a7-22e9-4622-bd22-6c8440c45df6)

## sdEgg
[⬆️](#nodegroup-previews)

![egg](https://user-images.githubusercontent.com/830253/163709740-97cdaf07-f59e-41df-9423-677d003f0bb4.jpg)

## sdEllipse
[⬆️](#nodegroup-previews)
Adapted from [Ellipse - SDF (trigless, 3 iter)](https://www.shadertoy.com/view/tt3yz7)

![ellipse](https://user-images.githubusercontent.com/830253/174478697-deae8771-d217-4b49-8a01-4d6d86d28721.png)

## sdEllipseN
[⬆️](#nodegroup-previews)
Adapted from [Ellipse - distance 2D II](https://www.shadertoy.com/view/4lsXDN) which uses the newton solver

![ellipsen](https://user-images.githubusercontent.com/830253/174478651-c2d3ea83-63c4-4ccd-9246-c4fe1341689a.png)

## sdFlatJoint
[⬆️](#nodegroup-previews)

![flatjoint1](https://user-images.githubusercontent.com/830253/165694070-111fd3ed-98f5-42ba-932c-0767762d63e7.png)
![flatjoint2](https://user-images.githubusercontent.com/830253/165694080-53bae100-acf1-4d21-a4ee-4301d4a74e89.png)

## sdRoundJoint
[⬆️](#nodegroup-previews)

![roundjoint1](https://user-images.githubusercontent.com/830253/165694527-9c751b44-fe80-4b93-a7e2-341c5c90b6ba.png)
![roundjoint2](https://user-images.githubusercontent.com/830253/165694533-93992097-be08-4653-b09f-093587bb9adf.png)

## sdHeart
[⬆️](#nodegroup-previews)

![heart](https://user-images.githubusercontent.com/830253/163709735-9c0d6483-dd0f-4e2e-b038-272bc170dbe2.jpg)

## sdHexagon
[⬆️](#nodegroup-previews)

![hexagon](https://user-images.githubusercontent.com/830253/163712366-1a7f66b4-85f2-4475-8b0e-18b6606e32b7.jpg)

## sdHexagram
[⬆️](#nodegroup-previews)

![hexagram](https://user-images.githubusercontent.com/830253/163712357-670162f6-8b55-43e4-8db1-ec8f1a7b3091.jpg)

## sdHorseshoe
[⬆️](#nodegroup-previews)

![horseshoe](https://user-images.githubusercontent.com/830253/163711407-a28f1132-dbb0-437d-8c66-5199c6106412.jpg)

## sdHyperbolicCross
[⬆️](#nodegroup-previews)

![hyperboliccross](https://user-images.githubusercontent.com/830253/189928154-d63a06fb-1890-49c8-8b1c-f74e17f41b23.png)

## sdMoon
[⬆️](#nodegroup-previews)

![moon](https://user-images.githubusercontent.com/830253/163712670-1236be86-5f71-43fb-83cd-4bf1e41e4d90.jpg)

## sdNgon
[⬆️](#nodegroup-previews)

![ngon](https://user-images.githubusercontent.com/830253/175825051-09e807d9-31de-414c-87b7-fa39453c45a4.png)

## sdOctogon
[⬆️](#nodegroup-previews)

![octogon](https://user-images.githubusercontent.com/830253/163712673-dbf55578-d26b-4d54-8f6a-81562a4ecd4c.jpg)

## sdOneOverX
[⬆️](#nodegroup-previews)

![oneoverx](https://user-images.githubusercontent.com/830253/211466970-7bd402e1-5f6c-434c-9d18-16bbff2fdd52.png)

## sdParabola
[⬆️](#nodegroup-previews)

![parabola](https://user-images.githubusercontent.com/830253/163712678-659c6f6e-b90a-4fe4-ae38-046e04a91be5.jpg)

## sdParabolaSegment
[⬆️](#nodegroup-previews)

![parabolasegment](https://user-images.githubusercontent.com/830253/163712682-b8e64ae7-25dc-4854-8e28-a399633450fe.jpg)

## sdParallelogram
[⬆️](#nodegroup-previews)

![parallelogram](https://user-images.githubusercontent.com/830253/163721792-44d25d49-1719-4898-882d-3f3c2b7c8551.jpg)

## sdPentagon
[⬆️](#nodegroup-previews)

![pentagon](https://user-images.githubusercontent.com/830253/163721801-6acee5b9-2342-4c18-a9cb-dd8f19f645c8.jpg)

## sdPie
[⬆️](#nodegroup-previews)

![pie](https://user-images.githubusercontent.com/830253/163721842-891193f0-48e3-4b9b-938e-025c245465fb.jpg)

## sdQuad
[⬆️](#nodegroup-previews)

![quad](https://user-images.githubusercontent.com/830253/163721847-4e4a5fc5-633e-4240-9a48-b0f5f0e4f806.jpg)

## sdQuadraticCircle
[⬆️](#nodegroup-previews)

![quadraticcircle](https://user-images.githubusercontent.com/830253/169975950-e3169fde-3859-4f71-a16c-fbf85faf1c64.png)

## sdRhombus
[⬆️](#nodegroup-previews)

![rhombus](https://user-images.githubusercontent.com/830253/163721858-fe6af50f-5093-4817-a694-9e32faa00c43.jpg)

## sdRoundedBox
[⬆️](#nodegroup-previews)

![roundedbox](https://user-images.githubusercontent.com/830253/163721868-f1c2d656-8ed9-40f0-8845-460fe1f0ea7f.jpg)

## sdRoundedX
[⬆️](#nodegroup-previews)

![roundedx](https://user-images.githubusercontent.com/830253/163721873-fb226a49-a266-4f14-bc08-35973d77c059.jpg)

## sdRoundedCross
[⬆️](#nodegroup-previews)

![roundedxross](https://user-images.githubusercontent.com/830253/163721880-6006a452-3762-460e-8c17-b8903e94803b.jpg)

## sdRing
[⬆️](#nodegroup-previews)

![sdRing](https://github.com/williamchange/b3dsdf/assets/830253/78256975-ea57-4e19-b1ed-9a7a8445d322)


## sdSegment
[⬆️](#nodegroup-previews)

![segment](https://user-images.githubusercontent.com/830253/163721882-f8563b37-c289-4266-8a2c-93937d96dd55.jpg)

## sdSpiral
[⬆️](#nodegroup-previews)

![spiral](https://user-images.githubusercontent.com/830253/166517100-32c24e7e-c465-4341-8d7c-e90797656738.png)

## sdSpiralArcs
[⬆️](#nodegroup-previews)

![arcs](https://user-images.githubusercontent.com/830253/166517483-87d4703e-e95d-4f56-ad11-f2c761e7f0fe.png)

## sdSpiralARound
[⬆️](#nodegroup-previews) Archimede Spiral with round caps

![saround](https://user-images.githubusercontent.com/830253/166517646-226fc3f7-e43f-4559-96d8-3b2fd7b68e70.png)

## sdSpiralASquare
[⬆️](#nodegroup-previews) Archimede Spiral with squared caps

![sasquare](https://user-images.githubusercontent.com/830253/166517831-b00790fe-f028-41bf-b13f-e76febc89cb1.png)

## sdStar
[⬆️](#nodegroup-previews)

![star](https://user-images.githubusercontent.com/830253/163721885-aac59c5c-f11f-4940-86c4-656c7065c56d.jpg)

## sdStar5
[⬆️](#nodegroup-previews)

![star5](https://user-images.githubusercontent.com/830253/163721888-bddc1df5-68ab-4543-9391-177be0ef3277.jpg)

## sdSquircle
[⬆️](#nodegroup-previews)

![squircle](https://user-images.githubusercontent.com/830253/169974290-307e9479-0161-4b99-b156-4fd4ade4e5dd.png)

## sdSquircleCheap
[⬆️](#nodegroup-previews)

![squirclecheap](https://user-images.githubusercontent.com/830253/169974308-699ad21e-0105-4d92-867c-5b8482488293.png)

## sdTrapezoid
[⬆️](#nodegroup-previews)

![trapezoid](https://user-images.githubusercontent.com/830253/165707294-c109979e-d727-4041-a874-4e20ba5328b9.png)

## sdTrapezoidY
[⬆️](#nodegroup-previews)

![trapezoidy](https://user-images.githubusercontent.com/830253/165707219-ff7529de-5946-4fbc-96c1-fd0d577ba5e9.png)

## sdTunnel
[⬆️](#nodegroup-previews)

![tunnel](https://user-images.githubusercontent.com/830253/163721894-728a7e64-7a81-423c-a1d3-dd2677de84c5.jpg)

## sdVesica
[⬆️](#nodegroup-previews)

![vesica](https://user-images.githubusercontent.com/830253/163721893-454bfa51-2032-4e23-a824-5b042650e333.jpg)

## sdVesicaSegment
[⬆️](#nodegroup-previews)

![vesicasegment](https://github.com/williamchange/b3dsdf/assets/830253/9789c7a4-5520-4b3c-a5ee-ba779a703030)

## sdSquareStairs
[⬆️](#nodegroup-previews)

![squarestairs](https://user-images.githubusercontent.com/830253/163715105-7ba14801-4cbe-43fa-9c14-349f12289f85.jpg)

## sdStairs
[⬆️](#nodegroup-previews)

![stairs](https://user-images.githubusercontent.com/830253/163738271-b752889f-4250-4ed8-aad7-76a1e3cc4397.jpg)

## sdUnevenCapsuleY
[⬆️](#nodegroup-previews) Adapted from [sdUnevenCapsuleY](https://www.shadertoy.com/view/4lcBWn)

![unevencapsuley](https://user-images.githubusercontent.com/830253/163709514-c97584e1-0092-4189-a473-109b19908b51.jpg)

## sdUnevenCapsule
[⬆️](#nodegroup-previews) Adapted from [sdUnevenCapsule](https://www.shadertoy.com/view/4lcBWn)

![unevencapsule](https://user-images.githubusercontent.com/830253/165140812-1bf1fd5d-c92f-400c-b83c-f2b8603931c7.png)

# 2D SDF Primitives (L-inf/Max Norm)

## sdBoxLN
[⬆️](#nodegroup-previews)

![boxln](https://user-images.githubusercontent.com/830253/174820055-dee0b0ab-db1a-4739-9930-da79945640f6.png)

## sdCircleLN
[⬆️](#nodegroup-previews)

![circleln](https://user-images.githubusercontent.com/830253/174820143-4348aa55-b7f0-4b66-9965-85de58a123a6.png)

## sdEllipseLN
[⬆️](#nodegroup-previews)

![ellipseln](https://user-images.githubusercontent.com/830253/174820256-a8c446e4-cca5-445f-97b7-5d179409388a.png)

## sdParabolaLN
[⬆️](#nodegroup-previews)

![parabolaln](https://user-images.githubusercontent.com/830253/174827629-1d6ce623-d434-4375-b8f3-142f8fea1b06.png)

## sdParabolaSegmentLN
[⬆️](#nodegroup-previews)

![parabolasegln](https://user-images.githubusercontent.com/830253/174837482-bf2f99b9-abad-4eb7-857d-91a02eb3de06.png)

## sdLineLN
[⬆️](#nodegroup-previews)

![lineln](https://user-images.githubusercontent.com/830253/174998071-75bb9309-f60e-4357-bd68-a4bbf1d7bcf1.png)

## sdRoundBoxLN
[⬆️](#nodegroup-previews)

![roundboxln](https://user-images.githubusercontent.com/830253/175025900-2b3e324b-3e74-41e9-96fc-0ad47cfd337b.png)

## sdRhombusLN
[⬆️](#nodegroup-previews)

![rhombusln](https://user-images.githubusercontent.com/830253/175032095-15bb137d-bbf3-44a5-a88b-cba128701e83.png)

# SDF Triangle

## sdTriangle
[⬆️](#nodegroup-previews)

![triangle](https://user-images.githubusercontent.com/830253/163722238-1392ab22-8f11-4aeb-92f5-40c792365f2d.jpg)

## sdTriangleIsoceles
[⬆️](#nodegroup-previews)

![triangleisoceles](https://user-images.githubusercontent.com/830253/163722244-2457cf7b-35ad-4279-bc4c-cf8e15a99a5d.jpg)

## sdTriangleEquilateral
[⬆️](#nodegroup-previews)

![triangleequilateral](https://user-images.githubusercontent.com/830253/163738128-597d9f92-4bd5-4d3f-ab00-c8d6bb10312f.jpg)

# SDF Polygon
## sdPolygon4
[⬆️](#nodegroup-previews)

![polygon4](https://user-images.githubusercontent.com/830253/163722564-85c0d35d-35be-4d86-a2be-a5f0b7f1f184.jpg)

## sdPolygon8
[⬆️](#nodegroup-previews)

![polygon8](https://user-images.githubusercontent.com/830253/163722566-450db622-3146-40ba-89ea-835fa52a9210.jpg)

# SDF Patterns

## sdRunes
[⬆️](#nodegroup-previews)
makes a rune in the 0..1 uv space (Adapted from [Shadertoy](https://www.shadertoy.com/view/MsXSRn))

![runes1](https://user-images.githubusercontent.com/830253/168308940-1dec08d2-46a3-473c-929d-cfcadf19079d.png)
![runes2](https://user-images.githubusercontent.com/830253/168308961-12976867-a7a5-461e-a126-b245128fe9db.png)
![runes3](https://user-images.githubusercontent.com/830253/168308970-e31e8d5a-edd7-4ed8-b1f7-7be77cf62b48.png)

## sdTruchet
[⬆️](#nodegroup-previews)

![truchet](https://user-images.githubusercontent.com/830253/168475562-9ad2247a-c959-469c-b2ef-65d52b8c996f.png)

# 3D SDF Primitives

## sdSphere
[⬆️](#nodegroup-previews)

![sphere](https://user-images.githubusercontent.com/830253/168407150-328e78d2-2069-4661-8aa4-8bcfdf618de0.png)

## sdBox3D
[⬆️](#nodegroup-previews)

![box3d](https://user-images.githubusercontent.com/830253/168407153-7eecafa6-460f-4192-97f2-78def4efebf6.png)

## sdBoxFrame
[⬆️](#nodegroup-previews)

![boxframe](https://user-images.githubusercontent.com/830253/168459146-12970776-f0bb-47f5-8ee2-c620265fdad0.png)

## sdCone
[⬆️](#nodegroup-previews)

![cone](https://user-images.githubusercontent.com/830253/175822182-be0824ba-57a4-4012-b8c1-dd774d972b84.png)

## sdCappedTorus
[⬆️](#nodegroup-previews)

![cappedtorus](https://user-images.githubusercontent.com/830253/168474032-8282350d-a232-4f00-b5f5-b16c917d7116.png)

## sdCappedCone
[⬆️](#nodegroup-previews)

![cappedcone](https://user-images.githubusercontent.com/830253/175819652-b2f95984-0952-4a3e-831e-d597adcd86cc.png)

## sdVerticalRoundCone
[⬆️](#nodegroup-previews)

![verticalroundcone](https://user-images.githubusercontent.com/830253/175884417-d41f01ba-13ff-4053-99f6-b15c7d3ab450.png)

## sdCutHollowSphere
[⬆️](#nodegroup-previews)

![cuthollowsphere](https://user-images.githubusercontent.com/830253/169597445-606f809e-deb8-4c08-803a-515451e5fd38.png)

## sdCutSphere
[⬆️](#nodegroup-previews)

![cutsphere](https://user-images.githubusercontent.com/830253/169638016-74fce75f-ec67-4184-9b83-7a0537e6faf0.png)

## sdDeathStar
[⬆️](#nodegroup-previews)

![deathstar](https://user-images.githubusercontent.com/830253/175810277-77511d96-ee98-4142-95d9-fa5b96197ccf.png)

## sdEllipsoid
[⬆️](#nodegroup-previews)

![ellipsoid](https://user-images.githubusercontent.com/830253/168503617-5345b7b8-8056-4303-81c4-35cf0364cd51.png)

## sdHexPrism
[⬆️](#nodegroup-previews)

![hexprism](https://user-images.githubusercontent.com/830253/175774683-cb119b03-b054-4a54-a151-4c8c8ea42342.png)

## sdTorus
[⬆️](#nodegroup-previews)

![torus](https://user-images.githubusercontent.com/830253/168408391-3d37b259-faa1-4064-89c4-ffc552e39213.png)

## sdTriangle3D
[⬆️](#nodegroup-previews)

![triangle3d](https://user-images.githubusercontent.com/830253/174478406-828203be-2d59-4463-a652-d08d88f6a142.png)

## sdTriPrismBound
[⬆️](#nodegroup-previews)

![triprismbound](https://user-images.githubusercontent.com/830253/175816567-fbf20d6a-6fef-4f29-8470-830fedf6a85b.png)

## sdTriPrism
[⬆️](#nodegroup-previews)

![triprism](https://user-images.githubusercontent.com/830253/175818666-f0924015-b3f9-4a91-8752-b3b6c173cb93.png)

## sdVerticalSegment
[⬆️](#nodegroup-previews)

![verticalsegment](https://user-images.githubusercontent.com/830253/168503734-c508f650-79bd-4231-988b-9cb4ada59520.png)

## sdVerticalCappedCone
[⬆️](#nodegroup-previews)

![Artboard](https://user-images.githubusercontent.com/830253/175782929-b48806ef-6a02-447b-9c77-93c662c18124.png)

## sdSegment3D
[⬆️](#nodegroup-previews)

![segment3d](https://user-images.githubusercontent.com/830253/168459446-652356e1-0e09-4666-8afd-58a239e3079e.png)

## sdSolidAngle
[⬆️](#nodegroup-previews)

![sdsolidangle](https://user-images.githubusercontent.com/830253/168737767-b98b58cf-e8ab-41a8-b670-f96061c8d9e2.png)

## sdLink
[⬆️](#nodegroup-previews)

![link](https://user-images.githubusercontent.com/830253/168415276-89ad0b72-79e3-4c50-9906-4bb9cd5c8fb2.png)

## sdOctahedron
[⬆️](#nodegroup-previews)

![Artboard](https://user-images.githubusercontent.com/830253/169638088-820cd1b9-b9da-4962-b830-22233397bbd4.png)

## sdBezier3D
[⬆️](#nodegroup-previews)

![bezier3d](https://user-images.githubusercontent.com/830253/168416624-065b4f39-185b-4661-aa5b-b1449d2e77fe.png)

## sdRoundedCylinder
[⬆️](#nodegroup-previews)

![roundedcylinder](https://user-images.githubusercontent.com/830253/175325006-cbc04c1e-851a-4ac5-a69d-2b0d6afd31c1.png)

## sdRoundCone
[⬆️](#nodegroup-previews)

![roundcone](https://user-images.githubusercontent.com/830253/175814773-b7a0e906-9370-4a4d-89ac-52843b4a9162.png)

## sdRhombus3D
[⬆️](#nodegroup-previews)

![rhombus3d](https://user-images.githubusercontent.com/830253/175781498-bc6a905f-e56e-46ac-b2b4-17fcdd440b69.png)

# SDF Operators

## opOnion
[⬆️](#nodegroup-previews)

![onion](https://user-images.githubusercontent.com/830253/163755846-2bbb2adb-6e1f-4fff-bcad-715c7fbdee50.jpg)

## opDilate
[⬆️](#nodegroup-previews) This is the same as subtracting a constant from a SDF

![dilate](https://user-images.githubusercontent.com/830253/165695547-e4dac3a8-f94b-4812-b982-a2db748e304e.png)

## opHermitePulse
[⬆️](#nodegroup-previews) Adapted from cubic_pulse (D6464)

![hermitepulse](https://user-images.githubusercontent.com/830253/165141922-342abb7e-6a9f-4b16-9d35-b37463053241.png)

## opDivide
[⬆️](#nodegroup-previews) Union with gap between SDFs

![divide](https://user-images.githubusercontent.com/830253/165143934-24bcecbd-8e3e-4550-8da0-b3f35b911196.png)

## opPipe
[⬆️](#nodegroup-previews) produces a cylindrical pipe that runs along the intersection (see [fOpPipe](https://mercury.sexy/hg_sdf/) for more info)

![pipe](https://user-images.githubusercontent.com/830253/165145324-e5c3c945-9f59-4676-823b-c4a6649d37b1.png)

## opExclusionXOR
[⬆️](#nodegroup-previews) Union with intersection removed

![exclusionxor](https://user-images.githubusercontent.com/830253/165144220-2d8fac8d-275d-4592-aa1e-57c9823b654b.png)

## opEngrave 
[⬆️](#nodegroup-previews) intersection with V-shaped cut out (see [fOpEngrave](https://mercury.sexy/hg_sdf/) for more info)

![engrave](https://user-images.githubusercontent.com/830253/165146577-eb4dd628-577d-4624-90bb-bc9b74e3817c.png)

## opGroove
[⬆️](#nodegroup-previews) intersection with groove cut out (see [fOpGroove](https://mercury.sexy/hg_sdf/) for more info)

![groove1](https://user-images.githubusercontent.com/830253/165148853-5fa92bc5-d900-4e7b-886d-5eeb3adf725b.png)
![groove2](https://user-images.githubusercontent.com/830253/165148862-dd846a7c-6bf9-4c6d-91cd-5585b4bf029b.png)

## opTongue
[⬆️](#nodegroup-previews) intersection with tongue cut out (see [fOpTongue](https://mercury.sexy/hg_sdf/) for more info)

![tongue](https://user-images.githubusercontent.com/830253/165149422-2b436b80-5b65-48ea-8d9e-6ef9bc307c44.png)

## opUnion
[⬆️](#nodegroup-previews)

![union](https://user-images.githubusercontent.com/830253/165149954-1087eac1-ff61-4da4-98ec-d32ce2ab6c44.png)

## opXor
[⬆️](#nodegroup-previews)

![opxor](https://github.com/williamchange/b3dsdf/assets/830253/997f3171-6051-471d-9379-afe06021e5c3)

# UV Operators

## opUVGrid
[⬆️](#nodegroup-previews)

![uvgrid](https://user-images.githubusercontent.com/830253/164175452-ebe22d11-e69c-4e04-a1aa-2fe4d65edad1.png)
![uvgridcellid](https://user-images.githubusercontent.com/830253/164175519-a9a712f8-2a6c-464c-8632-72245cb17bf3.png)
![uvgridrunningbond](https://user-images.githubusercontent.com/830253/168967636-02dcf720-deb7-4c82-8c75-99d5cc57d9e3.png)

## opUVRandomRotate
[⬆️](#nodegroup-previews)

![uvrandomrotate](https://user-images.githubusercontent.com/830253/164175859-dc4d8296-2504-4353-a024-d24250a8cb1b.png)

## opUVRandomFlip
[⬆️](#nodegroup-previews)

![uvrandomflip](https://user-images.githubusercontent.com/830253/165138869-8fc81a0e-a587-40a5-899c-b48d772e5157.png)

# Vector Operators

## opPolar
[⬆️](#nodegroup-previews)

![oppolar1](https://user-images.githubusercontent.com/830253/165139527-64322e23-566c-4b00-a82e-cdbd3ddf6a74.png)
![oppolar2](https://user-images.githubusercontent.com/830253/165139731-8a1dfc8b-d871-44d8-941d-27ce63316d5e.png)
![oppolar3](https://user-images.githubusercontent.com/830253/165140143-2327c236-16f2-4d00-9652-0fa30143eb23.png)

## opBend
[⬆️](#nodegroup-previews) Bend position

![Artboard](https://user-images.githubusercontent.com/830253/168415493-1f215ef5-aeb9-42f5-9278-a86fe160ef65.png)

## opElongate
[⬆️](#nodegroup-previews) Elongate along axes

![elongate](https://user-images.githubusercontent.com/830253/175336065-eeb2affe-5c5d-4de7-9e0a-bdd2bcf5128e.png)

# Tiling

## opHexagonGrid
[⬆️](#nodegroup-previews) Hexagon Grid

![hexgrid1](https://user-images.githubusercontent.com/830253/224950503-84774eda-9bec-436e-9a20-b94405c32f1a.png)
![hexgrid2](https://user-images.githubusercontent.com/830253/224950514-bb050914-be3a-45b3-92f4-edbdb793e423.png)
![hexgrid3](https://user-images.githubusercontent.com/830253/224950533-ce103356-6c42-489d-8cf8-312a1dce902a.png)
![hexgrid4](https://user-images.githubusercontent.com/830253/224950543-be9bd8be-77ac-4898-8daa-03af3481c2e0.png)
![hexgrid5](https://user-images.githubusercontent.com/830253/224950552-1626af01-9c81-4e26-805f-ae30e9fc7e9a.png)
![hexgrid6](https://user-images.githubusercontent.com/830253/224950560-ded51de8-4f72-48aa-9fd4-fe845f6f9220.png)

# Misc
## sdViewer
[⬆️](#nodegroup-previews)
Colorizes a distance field.

![sdviewer](https://user-images.githubusercontent.com/830253/164009892-3db907d5-bd0e-4e5d-91a1-16571a2cbe64.jpg)



